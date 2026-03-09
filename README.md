<div align="center">

# 🌐 Project Meridian

### Real-Time Urban Traffic Flow Optimization Engine

[![Status](https://img.shields.io/badge/Status-Research_Phase-blueviolet?style=for-the-badge)](https://github.com/iamahsanmehmood/project-meridian)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Contributors Welcome](https://img.shields.io/badge/Contributors-Welcome-orange?style=for-the-badge)](#-how-to-contribute)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![C#](https://img.shields.io/badge/C%23-.NET_8-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com)

**An open research project tackling one of computer science's hardest optimization problems: minimizing total urban commute time through real-time adaptive traffic signal control.**

*This problem is **NP-hard**. No known algorithm can solve it optimally at city scale. We're building the framework to try.*

[Problem Statement](#-the-problem) · [Mathematical Model](#-mathematical-formulation) · [Architecture](#-system-architecture) · [Roadmap](#-roadmap) · [Contribute](#-how-to-contribute)

</div>

---

## 🧠 The Problem

> **Given a city with `N` intersections, `M` roads, and `V` vehicles in real-time motion, find the optimal traffic signal timing configuration that minimizes the total travel time for all vehicles simultaneously.**

This is the **Network Signal Control Problem (NSCP)** — a generalization of the [Traffic Signal Optimization Problem](https://en.wikipedia.org/wiki/Traffic_optimization) that considers:

- 🚦 **Signal timing** — Green/red phase duration at every intersection
- 🚗 **Vehicle flow** — Real-time density and speed on every road segment
- 🔄 **Cascading effects** — Changing one signal affects downstream traffic
- ⏱️ **Time-dependence** — Optimal solutions change every few seconds
- 🎯 **Multi-objective** — Minimize delay, fuel consumption, emissions, and accident risk simultaneously

### Why Is This So Hard?

| Factor | Complexity |
|--------|-----------|
| Signal combinations | A city with 1,000 intersections, each with 4 phases of 10-120s, has **10^3000** possible configurations |
| Real-time constraint | Solution must be computed in **< 2 seconds** to be actionable |
| Coupled dynamics | Changing intersection A affects intersections B, C, D... (butterfly effect) |
| Stochastic inputs | Vehicle arrivals follow non-stationary Poisson processes |
| Conflicting objectives | Minimizing delay on Road X may increase delay on Road Y (zero-sum dynamics) |

**Known complexity class:** NP-hard (proven via reduction from [3-SAT](https://en.wikipedia.org/wiki/Boolean_satisfiability_problem))

---

## 📐 Mathematical Formulation

### Decision Variables

```
x_i,p,t ∈ {0, 1}    — Whether intersection i shows phase p at time t
g_i,p   ∈ [g_min, g_max]  — Green time duration for intersection i, phase p
o_i     ∈ [0, C]    — Offset of intersection i relative to cycle start
```

### Objective Function

Minimize the total network delay:

```
         N     T
min Z = Σ     Σ   [ d_i(t) · q_i(t) + w₁·f_i(t) + w₂·e_i(t) ]
        i=1   t=1

where:
  d_i(t) = average delay at intersection i at time t
  q_i(t) = queue length at intersection i at time t  
  f_i(t) = fuel consumption proxy (stop-and-go cycles)
  e_i(t) = emission estimate based on idle time
  w₁, w₂ = weight coefficients for multi-objective trade-off
```

### Constraints

```
1. Phase Conflict:     Σ_p x_i,p,t = 1          ∀i, ∀t  (exactly one phase active)
2. Minimum Green:      g_i,p ≥ g_min             ∀i, ∀p  (safety requirement)
3. Cycle Length:        Σ_p (g_i,p + L_p) = C_i   ∀i      (phases must fill cycle)
4. Flow Conservation:  q_in(i,t) - q_out(i,t) = Δq_i(t) ∀i, ∀t
5. Capacity:           q_i(t) ≤ Q_max_i          ∀i, ∀t  (no overflow)
6. Coordination:       |o_i - o_j| ≤ T_travel(i,j) for arterial pairs (i,j)
```

### Traffic Flow Model (Modified Lighthill-Whitham-Richards)

```
∂ρ/∂t + ∂(ρ·v(ρ))/∂x = 0

where:
  ρ(x,t) = vehicle density at position x, time t
  v(ρ)   = V_max · (1 - ρ/ρ_jam)     — Greenshields speed-density relation
  V_max  = free-flow speed
  ρ_jam  = jam density
```

### Queue Dynamics (Point Queue Model)

```
q_i(t+1) = max(0, q_i(t) + a_i(t) - s_i(t) · x_i,green,t)

where:
  a_i(t) = arrivals (Poisson distributed, λ from upstream)
  s_i(t) = saturation flow rate (vehicles/second during green)
```

---

## 🏗️ System Architecture

```mermaid
graph TB
    subgraph Data Layer
        S[🛰️ Sensor Simulation]
        D[📊 Traffic Data Feeds]
    end
    
    subgraph Core Engine
        P[🔄 Preprocessor<br/>Data normalization & fusion]
        M[📐 Mathematical Model<br/>LP/MILP formulation]
        O[⚡ Optimizer<br/>Metaheuristic solvers]
        RL[🤖 RL Agent<br/>Deep Q-Network]
    end
    
    subgraph Output
        V[📈 React Dashboard<br/>Real-time visualization]
        A[📱 Flutter App<br/>Mobile monitoring]
        API[🔌 REST API<br/>Integration endpoint]
    end
    
    S --> P
    D --> P
    P --> M
    M --> O
    M --> RL
    O --> V
    O --> A
    O --> API
    RL --> V
    RL --> A
```

### Component Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Simulator** | Python + SimPy | Generate synthetic traffic with configurable city topologies |
| **Optimizer** | C# / .NET 8 | Core MILP solver + metaheuristic algorithms (genetic, simulated annealing) |
| **RL Agent** | Python + PyTorch | Deep reinforcement learning for adaptive signal control |
| **Dashboard** | React + D3.js | Real-time visualization of traffic flow and signal states |
| **Mobile** | Flutter | Companion app for on-the-go monitoring |
| **API** | ASP.NET Core | REST endpoints for external integration |

---

## 🗺️ Roadmap

### Phase 1: Foundation (Current)
- [x] Problem formulation and mathematical model
- [x] Architecture design
- [x] Repository structure and documentation
- [ ] Basic grid-city traffic simulator (Python)
- [ ] Data structures for intersection and road graphs

### Phase 2: Classical Optimization
- [ ] Fixed-time signal optimization using Linear Programming
- [ ] Webster's formula implementation for isolated intersections
- [ ] TRANSYT-style hill climbing for arterial coordination
- [ ] SCOOT/SCATS-inspired adaptive algorithms
- [ ] Benchmark suite with known-optimal solutions for small networks

### Phase 3: AI-Powered Control
- [ ] Deep Q-Network (DQN) agent for single intersection
- [ ] Multi-Agent Reinforcement Learning (MARL) for network control
- [ ] Graph Neural Network for spatial traffic prediction
- [ ] Transfer learning across different city topologies
- [ ] Comparison: classical vs RL performance benchmarks

### Phase 4: Scale & Real-World
- [ ] OpenStreetMap integration for real city layouts
- [ ] Calibration with real traffic count data
- [ ] Distributed solver for city-scale (10,000+ intersections)
- [ ] Hardware-in-the-loop simulation
- [ ] Research paper draft

---

## 🔬 Research Questions (Open)

These are the core questions this project seeks to answer. Each can be an independent research track:

| # | Question | Discipline |
|---|----------|-----------|
| RQ1 | Can deep RL outperform classical MILP solvers for networks > 500 intersections? | AI vs Operations Research |
| RQ2 | What is the optimal decomposition strategy for city-scale signal optimization? | Graph Theory |
| RQ3 | How does the Braess paradox manifest in adaptive signal networks? | Game Theory |
| RQ4 | Can GNNs learn transferable traffic dynamics across different city topologies? | Machine Learning |
| RQ5 | What is the theoretical lower bound on total delay for a given OD matrix? | Queuing Theory |
| RQ6 | How to handle sensor failure gracefully in real-time optimization? | Fault Tolerance |
| RQ7 | Can federated learning enable privacy-preserving multi-city optimization? | Distributed Systems |

---

## 🤝 How to Contribute

We welcome researchers, engineers, mathematicians, and students! This project needs expertise across many disciplines.

### Who We're Looking For

| Role | Skills Needed | Good First Task |
|------|--------------|----------------|
| 🧮 **Mathematician** | Optimization, LP/MILP, graph theory | Prove tighter bounds on RQ5 |
| 🤖 **ML Engineer** | PyTorch, RL, GNNs | Implement DQN for single intersection |
| 🐍 **Python Developer** | SimPy, NumPy, NetworkX | Build the grid-city simulator |
| ⚙️ **C# Developer** | .NET 8, algorithms | Implement Webster's formula solver |
| 📊 **Frontend Dev** | React, D3.js, WebSocket | Build the traffic visualization dashboard |
| 📱 **Flutter Dev** | Dart, Material 3 | Create the mobile monitoring app |
| 📝 **Technical Writer** | LaTeX, research papers | Help document algorithms and results |

### Getting Started

1. **Read** the [Mathematical Model](docs/mathematical-model.md) to understand the problem
2. **Pick** a research question or roadmap item that interests you
3. **Open an issue** using one of our templates to discuss your approach
4. **Fork & PR** — all contributions are welcome, from typo fixes to algorithm implementations

### Contribution Types We Value

- 🔬 **Algorithm implementations** — classical or AI-based solvers
- 📊 **Benchmarks** — test results on different network sizes
- 📄 **Literature reviews** — summaries of relevant papers
- 🐛 **Bug reports** — in simulation or optimization logic
- 💡 **Research questions** — new angles we haven't considered

---

## 📚 References

1. Varaiya, P. (2013). *Max pressure control of a network of signalized intersections*. Transportation Research Part C.
2. Wei, H., et al. (2019). *PressLight: Learning Max Pressure Control for Real-World Traffic*. KDD.
3. Zheng, G., et al. (2019). *Learning Phase Competition for Traffic Signal Control*. CIKM.
4. Li, L., et al. (2016). *Traffic Signal Timing via Deep Reinforcement Learning*. IEEE Access.
5. Lighthill, M.J. & Whitham, G.B. (1955). *On kinematic waves: A theory of traffic flow on long crowded roads*. Proc. Royal Society.
6. Webster, F.V. (1958). *Traffic Signal Settings*. Road Research Technical Paper No. 39.
7. Robertson, D.I. (1969). *TRANSYT: A traffic network study tool*. Road Research Laboratory Report.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

## 👤 Author & Maintainer

**Ahsan Mehmood** — [LinkedIn](https://www.linkedin.com/in/iamahsanmehmood/) · [GitHub](https://github.com/iamahsanmehmood) · [XechTech](https://xechtech.com)

> *"The best way to predict the future is to optimize it."*

---

<div align="center">

**⭐ Star this repo if you believe traffic can be solved with code**

</div>
