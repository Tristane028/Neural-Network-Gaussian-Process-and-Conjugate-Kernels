# Neural Network Gaussian Process and Conjugate Kernels

**Author:** Tristan Endo  
**Course:** MATH 216B, taught by Professor Alexander Cloninger  
**Institution:** University of California, San Diego  
**Year:** Winter 2026

📄 [View Paper](https://docs.google.com/viewer?url=https://raw.githubusercontent.com/Tristane028/Neural-Network-Gaussian-Process-and-Conjugate-Kernels/main/NNGP_paper.pdf)

## Overview

This was my course project for MATH 216B. I wanted to know how the choice of activation function changes what a random neural network does to its inputs as the network gets deeper. For ReLU, erf and tanh, I derived the conjugate kernel in closed form and followed how the correlation between two inputs changes from one layer to the next. Then I built finite-width networks at a fixed width and checked whether their correlations followed the theory.

The framework is the Neural Network Gaussian Process (NNGP). When a fully connected network has random Gaussian weights, its outputs converge to a Gaussian process as the width goes to infinity. The covariance of that process is a kernel, called the **conjugate kernel**. It depends on the activation function, the depth and the weight variance.

## Contents

- Closed-form conjugate kernels for **ReLU**, **erf** and **tanh**
- The kernel recursion and how input correlations evolve layer by layer
- Kernel degeneracy, fixed points and expressivity as depth increases
- Finite-width experiments compared against the infinite-width NNGP predictions

## Key Results

- **ReLU degenerates.** Correlations climb toward 1 with depth, so the kernel becomes nearly constant and the network can barely tell its inputs apart.
- **erf and tanh decorrelate.** Their correlations settle at a fixed point below 1, which keeps inputs distinguishable and the network more expressive.
- A larger weight variance (σ²_w) speeds up degeneracy. Input normalization helps keep the kernel stable.
- At a fixed width, the finite networks track the deterministic recursion predicted by NNGP theory, in line with what Lee et al. (2018) reported.

## Limitations

All of the experiments use one fixed width. As a result, this project does not measure how quickly finite networks approach the infinite-width limit as the width grows.

## Background

The NNGP framework goes back to Neal (1994), who showed that networks with a single hidden layer and random weights converge to Gaussian processes in the infinite-width limit. Lee et al. (2018) extended this to deep networks and gave the layer-by-layer kernel recursion that this project builds on. The closed-form kernels for erf and ReLU come from Williams (1997) and Cho and Saul (2009).

## References

- Jaehoon Lee, Yasaman Bahri, Roman Novak, Samuel S. Schoenholz, Jeffrey Pennington and Jascha Sohl-Dickstein. *Deep Neural Networks as Gaussian Processes.* ICLR, 2018.
- Christopher K. I. Williams. *Computing with Infinite Networks.* NeurIPS, 1997.
- Youngmin Cho and Lawrence K. Saul. *Kernel Methods for Deep Learning.* NeurIPS, 2009.
- Radford M. Neal. *Bayesian Learning for Neural Networks.* PhD thesis, University of Toronto, 1994.
