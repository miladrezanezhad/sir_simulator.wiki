# 🦠 SIR Epidemic Simulator Wiki

Welcome to the official documentation wiki for the **SIR Epidemic Simulator**.

## 📚 Quick Links

- [Getting Started](#) - Installation and first simulation
- [SIR Model Tutorial](#) - Complete guide to SIR model
- [SEIR Model Tutorial](#) - Complete guide to SEIR model
- [Network Simulation](#) - Social network spread simulation
- [ML Prediction](#) - Machine learning forecasting
- [Scenario Comparison](#) - Compare intervention strategies
- [FAQ](#) - Frequently asked questions

## 🎯 What can you find here?

This wiki contains detailed documentation, tutorials, and examples that go beyond the main README.

### For Beginners
- Step-by-step installation guides
- First simulation walkthrough
- Understanding epidemic models

### For Researchers
- Mathematical background of SIR/SEIR models
- Parameter optimization techniques
- Customizing simulations

### For Developers
- Project structure explained
- Adding new features
- Running and writing tests

## 📊 Sample Use Cases

### Basic SIR Simulation
```python
from sir_simulator.core_models.sir_model import run_sir_simulation

df = run_sir_simulation(beta=0.5, gamma=0.2, S0=990, I0=10, R0=0, t_max=100)
```

### Network Spread Simulation
```python
from sir_simulator.core_models.network_model import SocialNetworkSimulator

sim = SocialNetworkSimulator(num_nodes=200, network_type='scale_free')
df = sim.simulate_spread(transmission_prob=0.4, recovery_prob=0.1)
```

## 🔗 External Resources

- [GitHub Repository](https://github.com/miladrezanezhad/sir_simulator)
- [PyPI Package](https://pypi.org/project/sir-epidemic/)
- [Issue Tracker](https://github.com/miladrezanezhad/sir_simulator/issues)

---

**Need help?** Open an issue or start a discussion on GitHub.
