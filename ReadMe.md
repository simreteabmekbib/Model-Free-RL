# Model-Free Reinforcement Learning & Value Function Approximation

![AAU Logo](https://ih1.redbubble.net/image.3139061756.9488/flat,750x,075,f-pad,750x1000,f8f8f8.jpg)
*(Addis Ababa University – Reinforcement Learning course materials)*

This repository contains educational implementations and experiments related to **model-free reinforcement learning** and **value function approximation**, developed as part of coursework and laboratory projects at Addis Ababa University (Department of Computer Science).

## Overview

The project is divided into two main parts:

1. **Model-Free RL Basics**  
   Introductory demonstrations using the **FrozenLake-v1** environment (tabular methods, Temporal Difference learning, SARSA, Q-Learning).

2. **Value Function Approximation Comparison**  
   Advanced comparison between **linear approximation** (Semi-gradient SARSA with polynomial features) and **non-linear approximation** (Deep Q-Network – DQN) on the **CartPole-v1** environment.

Both parts were developed in the context of the Reinforcement Learning course (ArIn-7043) and Masters-level laboratory work.

## Key Concepts Covered

### Part 1 – Model-Free RL Fundamentals

- Model-free vs model-based RL
- Temporal Difference (TD) learning – TD(0)
- On-policy vs Off-policy methods
- SARSA (on-policy TD control)
- Q-Learning (off-policy TD control)
- Value function estimation under uniform random policy
- Comparison between TD approximation and exact Dynamic Programming (DP) solution

**Environment used**: FrozenLake-v1 (4×4 deterministic gridworld)

**Main hyperparameters** (as used in experiments):
- γ (discount factor) = 0.99
- α (learning rate) = 0.15
- Episodes = 5000

### Part 2 – Value Function Approximation (Linear vs Neural)

- Linear approximation using polynomial features + Semi-gradient SARSA
- Non-linear approximation using Deep Q-Networks (DQN)
- Experience replay, target network stabilization
- ε-greedy exploration with decay
- Performance comparison on continuous state space task

**Environment used**: CartPole-v1

**Main results** (from one representative run):
- Linear SARSA: mean return ≈ 9.37 ± 0.70
- DQN: mean return ≈ 253.04 ± 4.85