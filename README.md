# Neuro-Genetic BTC Trader

This project is an experimental playground created to practice the implementation of **Genetic Algorithms (GA)** and **Neural Networks (NN)** from scratch using Python and NumPy. 

The goal was to observe how a population of digital agents can "evolve" trading strategies over time by interacting with real historical Bitcoin data downloaded via the Yahoo Finance API.

## Disclaimer
This project was developed for **educational and practice purposes**. While the agents show consistent evolution and fitness improvement during training, this model lacks many critical components required for real-world high-frequency or algorithmic trading (such as order book depth, latency simulation, and more advanced technical indicators). **It is not financial advice.**

## Project Architecture

The system is built on a "Survival of the Fittest" loop where neural networks act as the "brains" of trading agents, evolved through generations.

### 1. Neural Network (The Brain)
* **Architecture:** A Feed-forward Neural Network (Multi-Layer Perceptron) implemented purely in NumPy.
* **Inputs (49):** * 47 recent price percentage changes (Lookback window).
    * Current position status (Holding vs. Not Holding).
    * **Normalized RSI:** Calculated and scaled from -1 to 1 to help the network identify overbought and oversold conditions.
* **Outputs:** 3 possible actions (Hold, Buy, Sell) based on the highest activation value.

### 2. Genetic Algorithm (The Evolution)
* **Elitism:** The top performers of each generation pass their "DNA" (weights and biases) directly to the next generation to ensure the best strategies are never lost.
* **New Blood:** A percentage of completely random agents are introduced every generation to prevent stagnant local optima and maintain genetic diversity.
* **Mutation:** Offspring are created with a mutation rate that adds Gaussian noise to the weights of the parents, allowing for the discovery of new behaviors.

## Implemented Strategies

* **Progressive Fee Training:** To lower the "barrier to entry" for learning, the market fee starts at 0.0% and gradually increases to 0.1% over the first 50 generations. This allows agents to learn price patterns before being penalized by transaction costs.
* **Sharpe-lite Fitness:** The fitness function doesn't just look at final profit. It calculates `Mean Return - (Volatility * 0.5)`. This rewards stable, consistent growth and penalizes high-risk, volatile strategies.
* **Logarithmic Trading Bonus:** To prevent the population from becoming "lazy" (HODLing indefinitely to avoid fees), a logarithmic bonus is applied based on trade frequency, encouraging the agents to find entry and exit points.
* **Randomized Scenario Testing:** In each generation, agents are tested across multiple random time windows (scenarios) to ensure the strategy is robust and not just overfitted to a specific date range.

## Performance
The project successfully demonstrates that the population evolves. In early generations, agents typically lose money or remain stagnant. By later generations, the fitness scores improve significantly as agents learn to utilize the **RSI** and **price momentum** to navigate the transaction fee barrier effectively.

## Requirements
* `yfinance`: For downloading real-market data.
* `numpy`: For neural network mathematics and population management.
* `pandas`: For data manipulation and technical indicator calculations.
* `matplotlib`: For visualizing training progress and test results.
