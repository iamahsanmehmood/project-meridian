# Roadmap

## Phase 1: Foundation ← *Current*
**Timeline:** Q1 2026  
**Goal:** Establish the problem mathematically and build the simulation environment.

- [x] Formal problem statement and mathematical formulation
- [x] System architecture design
- [x] Repository structure, documentation, and contribution guidelines
- [ ] Grid-city topology generator (Python)
- [ ] Basic intersection model with phase transitions
- [ ] Vehicle arrival model (Poisson process)
- [ ] Delay and queue metrics collection
- [ ] Unit tests for simulator core

## Phase 2: Classical Optimization
**Timeline:** Q2 2026  
**Goal:** Implement established traffic engineering methods as baselines.

- [ ] Webster's formula for isolated intersection optimization
- [ ] TRANSYT-style offset optimization for arterial coordination
- [ ] Genetic Algorithm metaheuristic solver
- [ ] Simulated Annealing solver
- [ ] MILP formulation with Google OR-Tools
- [ ] Benchmark suite: 4-intersection, 16-intersection, 64-intersection grids
- [ ] Performance comparison framework

## Phase 3: AI-Powered Control
**Timeline:** Q3-Q4 2026  
**Goal:** Explore whether deep RL can outperform classical methods.

- [ ] OpenAI Gym environment wrapper for the simulator
- [ ] DQN agent for single isolated intersection
- [ ] Multi-Agent RL (independent learners) for network
- [ ] MAPPO (centralized training, decentralized execution)
- [ ] Graph Neural Network for state representation
- [ ] Transfer learning experiments across topologies
- [ ] RL vs Classical benchmark report

## Phase 4: Scale & Real-World
**Timeline:** 2027  
**Goal:** Move from synthetic grids to real city networks.

- [ ] OpenStreetMap parser for real intersection layouts
- [ ] Real traffic count data integration (open datasets)
- [ ] Distributed solver architecture for 10,000+ intersections
- [ ] Hardware-in-the-loop simulation capability
- [ ] Case study: Model a real Pakistani city district (e.g., F-7 Islamabad)
- [ ] Research paper submission to IEEE ITS or Transportation Research

---

*This roadmap is a living document. Priorities may shift based on contributor interest and research findings.*
