# Arshia Taghavinejad

I’m a computer science undergraduate at **Amirkabir University of Technology**. My current work focuses on **distributional reinforcement learning** and **world models**. I use Python, PyTorch and C++ for my experiments.

Imagine you need 8 points to win and have one move left. You can take 5 points or flip a fair coin for 0 or 10. Both choices average 5. Only the coin flip gives you a chance to win. How can an agent learn the full distribution of outcomes and use it to choose a move?

[LinkedIn](https://www.linkedin.com/in/arshia-taghavinejad) · [All repositories](https://github.com/123456Arshia?tab=repositories)

## Multi-agent reinforcement learning in Pac-Man

Two agents have 100 moves to catch a minimax-controlled Pac-Man on an unfamiliar map. I built a graph neural network that scores their moves as a pair. After the team learns to imitate an expert, does it still benefit from the expert’s guidance during reinforcement learning?

[![Capture rates for ten matched training seeds. Continued guidance improved capture in every pair, from 38.23% to 63.00% on average.](assets/pacman-capture.svg)](https://github.com/123456Arshia/PacMan-Multi-Agent-RL/blob/main/results/horizon/by_seed.csv)

Continued guidance raised the capture rate from **38.23% to 63.00%**. The gain held across **all 10 training seeds**. For each seed, I tested both policies on the same 2,400 starts across 12 held-out maps.

[Code](https://github.com/123456Arshia/PacMan-Multi-Agent-RL) · [Research report (PDF)](https://github.com/123456Arshia/PacMan-Multi-Agent-RL/blob/main/docs/paper.pdf) · [Results by seed](https://github.com/123456Arshia/PacMan-Multi-Agent-RL/blob/main/results/horizon/by_seed.csv) · [Reproduction guide](https://github.com/123456Arshia/PacMan-Multi-Agent-RL/blob/main/docs/HORIZON.md)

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
