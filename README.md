
Dataset
Market: Indian Equity Market


Index: NIFTY


Stocks: 40


Period: 2010–2019


Frequency: Daily


Features: Open, High, Low, Close, Volume
PPO-Based Stock Trading Using Reinforcement Learning
This repository contains the implementation of a Proximal Policy Optimization (PPO) based reinforcement learning agent for algorithmic stock trading using historical Indian equity market data. The project was completed as the endterm assignment for a Reinforcement Learning course and demonstrates the application of modern policy-gradient methods applied to a real-world financial decision-making problem.

Project Overview
The goal of this project is to design a trading agent that learns optimal buy, sell, and hold strategies by interacting with a simulated stock market environment. The problem is formulated as a Markov Decision Process (MDP) and solved using Proximal Policy Optimization (PPO) with an actor-critic architecture.
Key features of the project include:
Multi-asset portfolio trading


Continuous action space


Transaction cost modeling


Technical indicator–based state representation


PPO training implemented from scratch





Technical Indicators
RSI (Relative Strength Index)


MACD (Moving Average Convergence Divergence)


CCI (Commodity Channel Index)


ADX (Average Directional Index)


These indicators capture momentum, trend strength, and price deviation and are included in the agent’s state representation.

Reinforcement Learning Setup
State Space
Cash balance


Stock prices


Stock holdings


Technical indicators for each stock


Action Space
Continuous actions in the range [-1, 1] for each stock


Buy (> 0), Hold (0), Sell (< 0)


Transaction Costs
0.1% per trade to model realistic market friction


Reward Function
r_t = V_{t+1} - V_t
where V_t is the total portfolio value.
Learning Algorithm: PPO
Actor–Critic architecture


Clipped surrogate objective


Advantage estimation


Adam optimizer


Mini-batch training


Gradient clipping



Evaluation Metrics
Cumulative Return


Sharpe Ratio


Example results:
Cumulative Return ≈ 55%


Sharpe Ratio ≈ 0.08



How to Run
Clone the repository


Install dependencies


Place CSV files in the data/ directory


Train and evaluate the agent



