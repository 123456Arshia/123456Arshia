# Arshia Taghavinejad

I’m a computer science undergraduate at **Amirkabir University of Technology**. My current work focuses on **distributional reinforcement learning** and **world models**. I use Python, PyTorch and C++ for my experiments.

Imagine you need 8 points to win and have one move left. You can take 5 points or flip a fair coin for 0 or 10. Both choices average 5. Only the coin flip gives you a chance to win. How can an agent learn the full distribution of outcomes and use it to choose a move?

[LinkedIn](https://www.linkedin.com/in/arshia-taghavinejad) · [All repositories](https://github.com/123456Arshia?tab=repositories)

## Hidden Markov models in real time and in hindsight

I built [GlobeEyes HMM](https://github.com/123456Arshia/HMM_FIN), a C++ library for hidden Markov models. At step 10 in this example, a zero interrupts a string of ones. Did the hidden state change, or was that reading just noise?

[![Probability of hidden state 1 over 24 steps. At step 10, filtering gives 34.1% and smoothing gives 74.1%.](assets/state-estimates.svg)](https://github.com/123456Arshia/HMM_FIN/blob/main/results/trace.csv)

With the first 10 observations, the model gives state 1 a **34.1%** probability (*filtering*). With all 24 observations, it revises the probability for **that same step** to **74.1%** (*smoothing*).

[Technical report (PDF)](https://github.com/123456Arshia/HMM_FIN/blob/main/report/report.pdf) · [Example data](https://github.com/123456Arshia/HMM_FIN/blob/main/results/trace.csv) · [Reproduce the study](https://github.com/123456Arshia/HMM_FIN/blob/main/studies/README.md)

## Selected experiments

| Project | What I tested |
| --- | --- |
| [Neural warm starts](https://github.com/123456Arshia/NLA_NN) | I used a graph neural network to initialise sparse linear solvers. In two CPU benchmarks, a Jacobi start was faster on all 30 systems both methods solved. [Report (PDF)](https://github.com/123456Arshia/NLA_NN/blob/main/report/report.pdf) |
| [L-Town leak detection](https://github.com/123456Arshia/l-town-leak-detection) | I trained two neural networks on a simulated water system with 905 pipes. One detects leaks. The other ranks groups of pipes for inspection. [Study](https://github.com/123456Arshia/l-town-leak-detection/blob/main/docs/study.md) |
| [Oxford-IIIT Pet](https://github.com/123456Arshia/oxford-pet-multitask) | In a single-seed experiment, training a CNN to segment pets as well as classify them raised cat–dog macro-F1 from 92.74% to 94.67%. [Study](https://github.com/123456Arshia/oxford-pet-multitask/blob/main/docs/study.md) |
| [Rare-event simulation](https://github.com/123456Arshia/concrete-rare-event-simulation) | I estimated a tail probability for a fitted model of concrete strength. Across 20 runs of a million draws each, importance sampling cut mean absolute error by 88% compared with crude Monte Carlo. [Notebook](https://github.com/123456Arshia/concrete-rare-event-simulation/blob/main/notebooks/benchmark.ipynb) |
| [Time-series forecasting](https://github.com/123456Arshia/regression-time-series) | How much did past values add to five observed predictors? On a 52-point holdout, linear regression scored 1.57 RMSE and two converged SARIMAX fits scored 1.54 and 1.57. [Methods](https://github.com/123456Arshia/regression-time-series/blob/main/docs/methods.md) |

## Teaching, talks and software

- **Teaching** · I’ve worked as a programming teaching assistant. My public reinforcement learning examples cover [ε-greedy](https://github.com/123456Arshia/ReinforcementLearning/blob/main/EPSILON_GREEDY/EpsionGreedy.ipynb) and [upper confidence bound](https://github.com/123456Arshia/ReinforcementLearning/blob/main/UCB/UCB.ipynb) for multi-armed bandits, plus a [PyTorch DQN for CartPole](https://github.com/123456Arshia/ReinforcementLearning/blob/main/MDP/PoleBlance.py).
- **Conference talk** · Nazanin Roshandel Tavana and I presented our work on [fuzzy logic and reinforcement learning](https://panel.appless.ir/picture/download/8665_6_226046_6.pdf#page=15) at the 11th Annual Conference of the Iranian Association for Logic in 2024.
- **Software development** · I’ve built search and approval workflows with Django, Next.js and PostgreSQL, and prototyped computer vision tools for iOS with SwiftUI and OpenCV.
