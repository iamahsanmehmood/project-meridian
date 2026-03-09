# Contributing to Project Meridian

Thank you for your interest in contributing! This is a research project that genuinely needs experts from multiple disciplines.

## 🎯 Ways to Contribute

### For Mathematicians & Researchers
- Tighten bounds on optimization complexity
- Propose new formulations or decomposition strategies
- Review and validate mathematical models
- Add references to relevant academic papers

### For ML/AI Engineers
- Implement RL agents (DQN, PPO, MAPPO)
- Design reward functions for multi-objective optimization
- Train and benchmark models on different city topologies
- Explore GNN-based traffic prediction

### For Software Engineers
- Build the traffic simulator (Python + SimPy)
- Implement optimization algorithms (C# + OR-Tools)
- Create the visualization dashboard (React + D3.js)
- Build the mobile companion app (Flutter)

### For Everyone
- Report bugs and suggest improvements
- Add documentation and tutorials
- Review pull requests
- Share the project with others who might be interested

## 🚀 Getting Started

1. **Fork** this repository
2. **Read** the [Mathematical Model](docs/mathematical-model.md) to understand the problem
3. **Check** the [Roadmap](ROADMAP.md) for current priorities
4. **Pick** an open issue or propose a new one
5. **Create a branch** with a descriptive name: `feat/dqn-agent`, `docs/webster-proof`, `fix/queue-overflow`
6. **Submit a PR** with a clear description of your changes

## 📝 Pull Request Guidelines

- **One feature per PR** — keep changes focused
- **Include tests** where applicable
- **Document your algorithm** — explain the approach, time complexity, and any assumptions
- **Reference papers** if implementing an academic algorithm
- **Update the README** if adding new features

## 🏗️ Development Setup

### Simulator (Python)
```bash
cd src/simulator
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
python main.py
```

### Optimizer (C#)
```bash
cd src/optimizer
dotnet restore
dotnet run
```

### Dashboard (React)
```bash
cd src/dashboard
npm install
npm run dev
```

## 📐 Code Standards

- **Python:** PEP 8, type hints, docstrings for all public functions
- **C#:** Standard .NET conventions, XML comments for public APIs
- **JavaScript:** ESLint, functional components, hooks
- **Dart:** Official Dart style guide, documentation comments

## 🤝 Code of Conduct

Be respectful, constructive, and inclusive. We're building something complex together — disagreements about algorithm approaches are welcome, personal attacks are not.

## 💬 Communication

- **GitHub Issues** — For bugs, features, and research questions
- **Pull Requests** — For code and documentation contributions
- **Discussions** — For brainstorming and open-ended questions

---

*Every contribution, no matter how small, moves us closer to solving this problem. Thank you!*
