# System Architecture

## Overview

Project Meridian is structured as a modular pipeline: **Sense → Model → Optimize → Actuate → Visualize**.

```mermaid
graph LR
    subgraph Sense
        SIM[Traffic Simulator<br/>Python + SimPy]
        DATA[External Data<br/>OpenStreetMap / Sensors]
    end
    
    subgraph Model
        GRAPH[City Graph<br/>NetworkX]
        STATE[Traffic State<br/>Density, Speed, Queue]
    end
    
    subgraph Optimize
        MILP[MILP Solver<br/>C# + OR-Tools]
        META[Metaheuristics<br/>GA, SA, ACO]
        DRL[Deep RL Agent<br/>PyTorch DQN/PPO]
    end
    
    subgraph Actuate
        SIG[Signal Controller<br/>Phase Timing Output]
    end
    
    subgraph Visualize
        DASH[React Dashboard<br/>D3.js + WebSocket]
        APP[Flutter App<br/>Mobile Monitor]
    end
    
    SIM --> GRAPH
    DATA --> GRAPH
    GRAPH --> STATE
    STATE --> MILP
    STATE --> META
    STATE --> DRL
    MILP --> SIG
    META --> SIG
    DRL --> SIG
    SIG --> DASH
    SIG --> APP
    SIG --> SIM
```

## Component Details

### 1. Traffic Simulator (`src/simulator/`)

**Language:** Python 3.11+  
**Key Libraries:** SimPy, NetworkX, NumPy

**Responsibilities:**
- Generate synthetic traffic on configurable grid/random city topologies
- Model vehicle arrivals as non-stationary Poisson processes
- Simulate signal-controlled intersections with phase transitions
- Compute metrics: delay, queue length, throughput, fuel consumption estimate
- Export state snapshots for the optimizer at configurable intervals

**Core Classes:**
```
City          — Graph of intersections and road segments
Intersection  — Signal phases, queues, saturation flow rates
Road          — Capacity, free-flow speed, current density
Vehicle       — Origin, destination, current position, route
Simulator     — Main event loop (SimPy environment)
```

### 2. Optimization Engine (`src/optimizer/`)

**Language:** C# / .NET 8  
**Key Libraries:** Google OR-Tools, MathNet.Numerics

**Responsibilities:**
- Formulate the MILP based on current traffic state
- Implement classical methods: Webster's, TRANSYT hill-climbing
- Implement metaheuristics: Genetic Algorithm, Simulated Annealing, Ant Colony
- Solve within real-time constraint (< 2 seconds for network of 100 intersections)
- Return optimal signal timing plan

**Architecture Pattern:** Strategy pattern — each solver implements `ISignalOptimizer`

```csharp
public interface ISignalOptimizer
{
    SignalPlan Optimize(TrafficState state, OptimizationConfig config);
    string Name { get; }
    ComplexityClass Complexity { get; }
}
```

### 3. RL Agent (`src/simulator/` — Python)

**Framework:** PyTorch  
**Algorithms:** DQN, PPO, MAPPO (Multi-Agent PPO)

**State Space:** Queue lengths, current phases, time-of-day, upstream densities  
**Action Space:** Phase selection for each intersection  
**Reward:** Negative of total intersection delay

### 4. Dashboard (`src/dashboard/`)

**Stack:** React + Vite + D3.js + WebSocket

**Features:**
- Real-time city map with color-coded congestion
- Signal state visualization (green/red phases)
- Performance metrics charts (delay, throughput, queue)
- Solver comparison view (MILP vs GA vs RL side-by-side)
- Configuration panel for simulation parameters

### 5. Mobile App (`src/mobile/`)

**Stack:** Flutter + Material 3

**Features:**
- Live congestion map
- Intersection detail view
- Push notifications for congestion alerts
- Solver performance dashboard

## Data Flow

```
Every T seconds:
  1. Simulator produces TrafficState {queues, densities, speeds}
  2. State serialized to JSON via API
  3. Optimizer receives state, computes new SignalPlan
  4. SignalPlan sent back to Simulator (actuate)
  5. Dashboard receives both State + Plan via WebSocket
  6. Metrics logged to time-series database
  7. RL Agent observes (state, action, reward, next_state) tuple
```

## Performance Targets

| Network Size | Solver | Target Time | Status |
|-------------|--------|------------|--------|
| 10 intersections | MILP (exact) | < 100ms | 🔲 Not started |
| 100 intersections | Metaheuristic | < 2s | 🔲 Not started |
| 1,000 intersections | RL Agent | < 500ms | 🔲 Not started |
| 10,000+ intersections | Distributed RL | < 5s | 🔲 Not started |
