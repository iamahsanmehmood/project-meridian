# Traffic Simulator Specification

## Overview

The simulator generates synthetic traffic on configurable city topologies and provides the environment for testing optimization algorithms.

## Core Requirements

### City Topology Generator

```python
# Grid city
city = CityGenerator.grid(rows=5, cols=5, block_size=200)  # 25 intersections

# Random network
city = CityGenerator.random(n_intersections=50, connectivity=0.3)

# From OpenStreetMap (Phase 4)
city = CityGenerator.from_osm(bbox=(33.69, 72.98, 33.74, 73.05))  # Islamabad F-7
```

### Intersection Model

Each intersection has:
- **Approaches:** 2-4 incoming road segments
- **Phases:** Configurable signal phases (e.g., NS-green + EW-red)
- **Timing:** Green duration, yellow/all-red clearance, cycle length
- **Queues:** Per-approach queue with maximum capacity

### Vehicle Model

- **Generation:** Poisson arrivals at network entry points
- **Routing:** Shortest-path (Dijkstra) with optional stochastic perturbation
- **Behavior:** Car-following model (simplified Newell's)
- **Metrics:** Track delay, stops, travel time per vehicle

### Simulation Loop

```
for each time_step (1 second resolution):
    1. Generate new vehicles at entry points
    2. Update vehicle positions (car-following)
    3. Process intersection queues
    4. Update signal phases (check timing plan)
    5. Collect metrics (delay, queue, throughput)
    6. Emit state snapshot every T seconds
```

## Output Format

```json
{
  "timestamp": 1234567890,
  "intersections": [
    {
      "id": "int_001",
      "current_phase": 2,
      "queues": {"north": 12, "south": 8, "east": 3, "west": 15},
      "delay": 23.5,
      "throughput": 45
    }
  ],
  "network_metrics": {
    "total_delay": 1234.5,
    "avg_speed": 28.3,
    "total_vehicles": 500,
    "completed_trips": 120
  }
}
```

## Performance Requirements

| Network Size | Step Time | Memory |
|-------------|----------|--------|
| 25 intersections | < 10ms | < 100MB |
| 100 intersections | < 50ms | < 500MB |
| 1000 intersections | < 200ms | < 2GB |

---

*This specification evolves as we learn what the optimizer needs. Open an issue to suggest changes.*
