# Mathematical Model — Formal Specification

## 1. Network Representation

The urban road network is modeled as a directed graph **G = (N, A)** where:

- **N** = Set of nodes (intersections), |N| = n
- **A** = Set of arcs (road segments), |A| = m
- Each arc (i,j) ∈ A has:
  - `C_ij` = capacity (vehicles/hour)
  - `L_ij` = length (meters)
  - `v_ij^free` = free-flow speed (m/s)
  - `ρ_ij^jam` = jam density (vehicles/km)

## 2. Signal Control Variables

Each intersection i ∈ N has:
- **P_i** = set of signal phases (typically 2-8)
- **g_i,p** = green time for phase p (decision variable)
- **C_i** = cycle length = Σ_p (g_i,p + L_i,p) where L_i,p = lost time
- **o_i** = offset from reference clock (coordination variable)

## 3. Traffic Flow Model

We use the **Cell Transmission Model (CTM)** for macroscopic flow:

```
Fundamental Diagram:
  q = min(v_free · ρ,  w · (ρ_jam - ρ))

where:
  q     = flow (vehicles/hour)
  ρ     = density (vehicles/km)
  v_free = free-flow speed
  w     = backward wave speed ≈ v_free / (ρ_jam/ρ_crit - 1)
  ρ_crit = critical density at maximum flow
```

### Cell Update Rule

```
n_i(t+1) = n_i(t) + y_i(t) - y_{i+1}(t)

where:
  n_i(t)   = number of vehicles in cell i at time t
  y_i(t)   = flow from cell i-1 to cell i
  y_i(t)   = min(n_{i-1}(t), Q_i, (N_i - n_i(t)) · δ_i)
  
  Q_i = maximum flow of cell i
  N_i = maximum occupancy of cell i
  δ_i = w/(w + v_free) ratio for receiving capacity
```

## 4. Optimization Problem

### 4.1 Fixed-Time Optimization (Phase 1 target)

```
Minimize:    Z = Σ_i Σ_t [ d_i(t) + α·s_i(t) ]

Subject to:
  (C1) Σ_p g_i,p + Σ_p L_i,p = C_i           ∀i ∈ N
  (C2) g_i,p ≥ g_min                           ∀i ∈ N, ∀p ∈ P_i
  (C3) g_i,p ≤ g_max                           ∀i ∈ N, ∀p ∈ P_i
  (C4) C_min ≤ C_i ≤ C_max                     ∀i ∈ N
  (C5) q_i,p ≤ s_i,p · (g_i,p / C_i)          ∀i ∈ N, ∀p ∈ P_i  (capacity)
  (C6) d_i = Σ_p (0.5·C_i·(1-λ_i,p)²) / (1-min(1,x_i,p)·λ_i,p)    (Webster delay)

where:
  d_i(t) = average delay at intersection i
  s_i(t) = total stops at intersection i
  α      = stop penalty weight
  λ_i,p  = g_i,p / C_i (effective green ratio)
  x_i,p  = q_i,p / (s_i,p · λ_i,p) (degree of saturation)
  s_i,p  = saturation flow rate for phase p
```

### 4.2 Webster's Optimal Cycle Length (Baseline)

```
C_opt = (1.5·L + 5) / (1 - Y)

where:
  L = total lost time per cycle = Σ_p L_p
  Y = Σ_p y_p = Σ_p max(q_j/s_j) for all approaches j in phase p

Optimal green split:
  g_p = (y_p / Y) · (C_opt - L)
```

### 4.3 Arterial Coordination (Green Wave)

For arterials with intersections i₁, i₂, ..., iₖ:

```
Bandwidth Maximization:
  max B = min_k (g_{i_k} - 2·|o_{i_k} - o_{i_{k-1}} - T_{travel}|)

Subject to:
  o_{i_k} - o_{i_{k-1}} = T_{travel}(i_{k-1}, i_k)  (ideal green wave)
  T_travel = L_{i_{k-1},i_k} / v_progression          (travel time)
```

## 5. Complexity Analysis

| Problem Variant | Complexity | Reference |
|----------------|-----------|-----------|
| Single intersection, fixed arrivals | O(|P|) — polynomial | Webster (1958) |
| Single intersection, stochastic | O(|P|·|S|) — polynomial | Newell (1989) |
| Network fixed-time, no coordination | NP-hard | Garey & Johnson (1990) |
| Network fixed-time, with coordination | NP-hard | Papageorgiou et al. (2003) |
| Network adaptive, real-time | PSPACE-hard | Conjectured |

## 6. Evaluation Metrics

```
Total Delay:        D = Σ_i Σ_v (t_actual - t_freeflow) for all vehicles v at intersection i
Throughput:         Θ = vehicles_completed / time_period
Queue Length:       Q_avg = (1/n) Σ_i max_t(q_i(t))
Stops:              S = Σ_v count(v.speed transitions through 0)
Fuel Estimate:      F = Σ_v (c_idle · t_idle + c_accel · n_accel)
Level of Service:   LOS = {A,B,C,D,E,F} based on average delay thresholds
```

---

*This model will be refined as research progresses. Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).*
