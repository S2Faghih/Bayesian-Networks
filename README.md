# Probabilistic Modeling with Bayesian Networks

This project contains the implementation and analysis of Probabilistic Models using Bayesian Networks. The project focuses on answering probability queries using both **Exact** and **Approximate Inference** methods across two distinct scenarios.

## Modeled Scenarios & Algorithms

The project models two completely independent problems to highlight the strengths and weaknesses of different inference techniques:

### 1. Alarm Fault-Detection System (Exact Inference)

A causal Bayesian Network modeling a nuclear power plant's alarm system, taking into account the core temperature, gauge readings, and the probability of faulty components.
Since the network is small, it is used to evaluate **Exact Inference** methods:

- **Inference by Enumeration:** Accurately computes probabilities by summing over all hidden variables, though it is computationally expensive ($O(2^n)$).
- **Variable Elimination:** Optimizes the exact inference by avoiding the generation of a full joint distribution, instead combining factors and eliminating irrelevant variables early. Both exact methods yield identical results, but Variable Elimination is significantly faster.

### 2. Frisbee Team Matches (Approximate Inference)

A dynamically scaling Bayesian Network that predicts the outcomes (Win, Lose, Tie) of matches between multiple teams (3 to 6 teams) based on their latent skill levels.
As the number of teams increases, the network's complexity grows exponentially, making exact inference infeasible and requiring **Approximate Inference (Sampling)**:

- **Rejection Sampling:** Generates samples from the prior distribution and rejects those inconsistent with the evidence. It shows high variance and poor performance when the evidence is rare.
- **Likelihood Weighting:** Fixes evidence variables and weights each sample by the likelihood of the evidence, yielding much more stable results than Rejection Sampling.
- **Gibbs Sampling:** An MCMC algorithm that iteratively samples variables conditioned on their Markov Blanket. It converges quickly and provides the most stable and accurate approximations for larger networks in this model.

## Project Structure

- `bayes_model.ipynb` (Jupyter Notebook): Contains the Python implementations for the Bayesian Networks, exact inference algorithms, and sampling methods.
- `utils/`: Directory containing the helper classes for creating Nodes and Bayesian Networks (`bayes_net.py`, `vis.py`).
