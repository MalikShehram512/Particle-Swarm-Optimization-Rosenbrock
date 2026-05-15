# Particle Swarm Optimization (PSO) using DEAP

This repository contains a Python implementation of the **Particle Swarm Optimization (PSO)** algorithm. The project focuses on finding the global minimum of the **Rosenbrock function**, a popular non-convex function used as a performance test problem for optimization algorithms.

## 🚀 Overview
The optimization is built using the **DEAP (Distributed Evolutionary Algorithms in Python)** framework. PSO is a computational method that optimizes a problem by iteratively trying to improve a candidate solution with regard to a given measure of quality.

### The Optimization Problem: Rosenbrock Function
The objective is to minimize:
$$f(x_1, x_2) = 100(x_2 - x_1^2)^2 + (1 - x_1)^2$$
* **Global Minimum**: $f(1, 1) = 0$.
* **Search Space**: $x_1, x_2 \in [-5.0, 5.0]$.

## 🛠️ Features
- **Library Integration**: Uses the DEAP framework for swarm management and operator definitions.
- **Reproducibility**: Includes a fixed random seed (42) for consistent results.
- **Visualizations**: 
  - Convergence plot (Best Fitness vs. Generation).
  - Trajectory plot (Best Particle Position vs. Generation).
- **Detailed Logs**: Prints swarm status, fitness values, and velocity updates for every generation.

## 📊 PSO Configuration
The algorithm is configured with the following parameters:
- **Swarm Size**: 50 particles
- **Generations**: 30
- **Inertia Weight ($W$)**: 0.75
- **Cognitive Constant ($C1$)**: 1.5
- **Social Constant ($C2$)**: 2.0
- **Velocity Limits**: Between -2.0 and 2.0

## 💻 Prerequisites
Ensure you have Python installed, along with the following libraries:
```bash
pip install deap matplotlib
