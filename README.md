# The False Strategy Theorem

A study and computational reproduction of [**The False Strategy Theorem: A Financial Application of Experimental Mathematics**](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3221798), by Marcos López de Prado and David H. Bailey.

This repository contains a Jupyter notebook exploring the effects of selection bias and multiple testing in financial strategy evaluation. It aims to reproduce Figures 1 and 2 from the paper while developing an understanding of the mathematical concepts behind them.

## Motivation

Suppose we test several trading strategies and select the one with the highest Sharpe ratio. Can we trust its apparent performance?

Not necessarily. Even if none of the strategies has genuine predictive power, testing a sufficiently large number of strategies can produce an apparently exceptional Sharpe ratio purely by chance.

This phenomenon is known as **selection bias**. The more strategies we test, the greater the likelihood of selecting one that performs well simply due to random variation.

The False Strategy Theorem provides a mathematical framework for understanding this phenomenon and its implications for financial research.

## Contents

The notebook covers the following topics:

### 1. Selection Bias and Multiple Testing

Introduces the problem of selecting the best-performing strategy from multiple trials and explains why its observed performance can be misleading.

### 2. Probabilistic Sharpe Ratio (PSR)

Derives the sampling variance of the estimated Sharpe ratio using the Central Limit Theorem and the Delta Method.

The PSR measures the probability that the true Sharpe ratio exceeds a specified benchmark, given the observed Sharpe ratio.

### 3. Deflated Sharpe Ratio (DSR)

Introduces the DSR as an extension of the PSR that accounts for selection bias arising from multiple testing.

It adjusts the benchmark Sharpe ratio to account for the expected maximum Sharpe ratio obtained when testing multiple strategies under the null hypothesis.

### 4. Monte Carlo Simulations

Implements Monte Carlo simulations to reproduce Figures 1 and 2 from the original paper. We also explain how to construct the 2D heatmap using Matplotlib's pcolormesh.

The simulations investigate how the distribution and expected maximum of observed Sharpe ratios change as the number of independent trials increases.

## Reference

López de Prado, M., & Bailey, D. H. [*The False Strategy Theorem: A Financial Application of Experimental Mathematics*](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3221798).

This repository is an educational and computational reproduction of the ideas presented in the paper. It is intended for learning and research purposes.
