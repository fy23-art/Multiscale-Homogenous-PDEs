# Multiscale-Homogenous-PDEs

# Multiscale Finite Element Method (MsFEM) in 1D

An implementation and convergence analysis of the **Multiscale Finite Element Method (MsFEM)** compared against the **Classical Finite Element Method (FEM)** for solving Partial Differential Equations (PDEs) with highly oscillatory coefficients.

## Problem Overview

This repository focuses on solving the 1D elliptic boundary value problem with an engineered, highly oscillating diffusion coefficient $a_\epsilon(x)$:

$$-\frac{d}{dx}\left(a_\epsilon(x) \frac{du_\epsilon}{dx}\right) = f(x) \quad \text{in } (0,1)$$

Subject to Dirichlet boundary conditions:
$$u_\epsilon(0) = u_\epsilon(1) = 0$$

Where the material coefficient oscillates rapidly with an exploration parameter $\epsilon = 2^{-5}$:
$$a_\epsilon(x) = \frac{1}{2 + \cos\left(2\pi \frac{x}{\epsilon}\right)}, \quad f(x) = 1$$

### The Challenge with Classical Methods
In traditional finite element methods, capturing the microscale behavior requires a mesh parameter $h$ smaller than $\epsilon$ ($h < \epsilon$). If a coarse mesh ($H > \epsilon$) is selected, classical linear hat functions miss the rapid variations in $a_\epsilon(x)$, leading to severe numerical resonance errors and incorrect macroscopic approximations.

## Methodology

To resolve this limitation efficiently, this project implements **MsFEM**, which establishes problem-adapted coarse space basis functions ($\Lambda_j^{ms}$) instead of traditional polynomial basis shapes. 

1. **Microscale Profiling:** Basis functions are derived by locally solving the homogeneous operator on each element using the true oscillatory material tensor.
2. **Coarse-Grid Solving:** The global problem is assembled and computed on a macroscopic mesh grid ($H \gg \epsilon$), achieving high accuracy without uniform fine-scale refinement.
3. **Homogenization Comparison:** The results are benchmarked against an analytical homogenized solution $u_0(x)$ derived from effective medium properties.

## Code Structure & Implementation

The repository contains:
* `Heterogeneous_PDEs.ipynb`: A comprehensive Jupyter Notebook documenting the mathematical workflows, solver setups, error calculations, and visualization steps.

### Main Implementations
* **Exact & Homogenized Benchmarks:** Numerical formulations computing analytic bounds and the idealized macro-solution.
* **Classical Linear FEM:** Standard continuous Galerkin implementation over variable mesh step resolutions.
* **MsFEM Solver:** Numerical generation of local boundary value problems to synthesize multiscale basis matrices.
* **Error Analysis Module:** Comprehensive matrix evaluation measuring $L^2$ error metrics across distinct configurations ($H = 2^{-1}, 2^{-3}, 2^{-5}$).

## Performance & Convergence

The code computes and structures comparative structural performance across mesh intervals:

| Coarse Mesh Size ($H$) | $L^2$-Error (MsFEM) | Max Resonant Variance |
|:---:|:---:|:---:|
| $2^{-1}$ | 0.043619 | Base Deviation |
| $2^{-3}$ | 0.011047 | Attenuated |
| $2^{-5}$ | 0.000164 | Minimal Error |

### Visualizations Included
1. **Material Oscillations:** Profiles displaying the aggressive micro-fluctuations of $a_\epsilon(x)$ against the smooth macroscopic output envelope.
2. **Basis Adaptivity:** Comparisons demonstrating how MsFEM basis shapes wrinkle adaptively to follow rapid changes in material properties compared to straight traditional linear elements.
3. **Approximation Profiles:** Solution curves mapping MsFEM variations closely overlapping the exact analytical line.

## Bash
git clone [https://github.com/YOUR_USERNAME/MsFEM-1D.git](https://github.com/YOUR_USERNAME/MsFEM-1D.git)
cd MsFEM-1D

## References
A. Målqvist and D. Peterseim. Numerical homogenization by localized orthogonal decomposition.
T.Y. Hou and X.H. Wu. A Multiscale Finite Element Method for Elliptic Problems in Two-Dimensional Heterogeneous Media.
jupyter notebook Heterogeneous_PDEs.ipynb
