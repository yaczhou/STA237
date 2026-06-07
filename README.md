# STA237 — Automatic Change-Point Detection in Time Series via Deep Learning

Studied a deep learning framework for offline change-point detection that reinterprets CUSUM and likelihood-ratio tests as neural network classifiers. Analyzed generalization bounds using VC-dimension theory, reproduced simulations under multiple noise structures, and investigated implicit regularization in overparameterized neural networks.

---

## Overview

This project studies the theoretical and empirical connections between classical change-point detection methods and neural network classifiers for time series data.

The main idea is that classical procedures such as CUSUM and likelihood-ratio tests can be represented as shallow neural networks, allowing change-point detection to be formulated as a supervised learning problem.

The project combines statistical learning theory, neural network approximation, and numerical experiments for offline change-point detection.

---

## Main Topics

* Change-point detection in time series
* CUSUM and likelihood-ratio statistics
* Neural network representations of classical tests
* VC-dimension generalization bounds
* Implicit regularization in deep learning
* Robustness under model misspecification

---

## Theoretical Results

The project analyzes:

* Neural network representations of CUSUM-based classifiers
* Generalization bounds using VC-dimension theory
* Approximation and estimation error decomposition
* Effects of network depth and width on complexity bounds
* Extensions from shallow to deep architectures

Theoretical results are compared with classical statistical procedures under both ideal and misspecified settings.

---

## Numerical Experiments

Simulation studies were reproduced under multiple noise structures, including:

* Independent Gaussian noise
* Autoregressive dependence
* Random correlation structures
* Heavy-tailed Cauchy noise

Additional experiments investigated:

* Width and depth scaling
* Label noise stress tests
* Learning-rate and batch-size effects
* Generalization behavior of overparameterized networks

---


## References

* Bartlett et al. (2019), *Nearly-tight VC-dimension bounds for piecewise linear neural networks*
* Classical CUSUM and likelihood-ratio methods for change-point detection
* Recent work on neural-network-based change-point detection
