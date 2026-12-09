# SINDy_AMOC_tipping
Uses Sparse Identification of Nonlinear Dynamics (SINDy) to identify governing equations for the Atlantic Meridional Overturning Circulation (AMOC) and detect tipping points in the climate. Uses a five-box model as the test case. Experimental code.



## Overview

This experimental code investigates the use of Sparse Identification of Nonlinear Dynamics (SINDy) to identify governing equations and detect changes in dynamical stability associated with climate tipping points. The focus is the Atlantic Meridional Overturning Circulation (AMOC), using the five-box salinity-only Cimatoribus–Castellana Model (CCM) as a test system.

The primary objective is to determine whether a physics-informed SINDy framework can recover the governing equations of the AMOC, reproduce changes in local stability, and accurately identify the approach to a saddle-node bifurcation. Particular attention is given to the robustness of equation recovery and stability predictions when measurements are contaminated with noise.

LLM Disclosure: ChatGPT used for coding assistance and the creation of this README file.

## Research Objectives

The project investigates three main questions:

1. **Governing equation identification:** Can SINDy recover the governing equations of the five-box AMOC model using physically informed feature libraries?
2. **Stability and bifurcation recovery:** Can the learned dynamical system reproduce the equilibrium structure, Jacobian eigenvalues, and saddle-node bifurcation of the original model, including when the bifurcation lies outside the training-data range?
3. **Robustness to measurement noise:** How do measurement noise and numerical derivative estimation affect the recovery of physical coefficients, vector-field predictions, and bifurcation locations?

## Methodology

### 1. Physics-Informed System Identification

The project implements the salinity-only five-box Cimatoribus–Castellana model (CCM), consisting of five independent state variables:

- Atlantic thermocline salinity
- Southern thermocline salinity
- Northern salinity
- Southern salinity
- Pycnocline depth

Deep-box salinity is calculated diagnostically using salt conservation.

Rather than relying exclusively on a generic polynomial feature library, the implementation constructs **five equation-specific physics-informed feature libraries**, one for each governing equation. These libraries incorporate physically motivated transport terms, including advective fluxes, gyre transports, freshwater forcing, and reciprocal pycnocline-depth dependence.

This approach aims to improve the interpretability and sparsity of the identified equations while preserving the physical structure of the original model.

### 2. Recovery of Dynamical Stability and Bifurcations

The learned SINDy model is used to reconstruct the vector field and investigate its stability properties.

The analysis includes:

- Recovery of the AMOC-on equilibrium branch.
- Comparison of exact and learned Jacobian eigenvalues.
- Identification of the dominant eigenvalue and changes in local stability.
- Numerical continuation toward the saddle-node bifurcation.
- Independent recovery of the bifurcation location using an augmented equilibrium/nullvector system.
- Comparison of the complete Jacobian spectra near the bifurcation.
- Verification of saddle-node nondegeneracy conditions.

An important aspect of the experiment is that the training trajectories are restricted to the stable branch, allowing investigation of whether the learned model can recover a bifurcation beyond the range of freshwater forcing represented in its training data.

### 3. Robustness to Measurement Noise

A final set of experiments investigates the effects of noisy observations on equation identification and stability recovery.

Independent Gaussian measurement noise is added to the five state variables at several noise levels, with noise magnitudes scaled relative to the characteristic variation of each state variable.

Three numerical differentiation approaches are compared:

- Finite differences
- Savitzky–Golay differentiation
- Cubic smoothing splines

For each combination of noise level and differentiation method, multiple independent noise realizations are generated.

The resulting SINDy models are evaluated using:

- Physical coefficient recovery.
- Held-out derivative prediction accuracy.
- Vector-field reconstruction error.
- Feature-matrix rank and condition numbers.
- Saddle-node bifurcation location error.
- Dominant eigenvalue error.
- Full Jacobian spectrum error.

This allows us to distinguish the effects of measurement noise, derivative estimation, and sparse regression on the recovery of dynamical stability.

## Implementation

The notebook uses Python and the following scientific computing packages:

- NumPy
- SciPy
- Matplotlib
- Pandas
- scikit-learn
- PySINDy

The experiments use synthetic trajectories generated directly from the CCM, with controlled freshwater forcing and perturbed initial conditions.

The notebook also generates diagnostic visualizations, learned governing equations, coefficient tables, stability comparisons, and numerical performance metrics.

## Limitations and Scope

The current implementation is a controlled system-identification study rather than a direct prediction of real-world AMOC collapse.

In particular:

- The experiments use the salinity-only five-box CCM, rather than a fully coupled ocean-climate model.
- The physics-informed feature libraries incorporate the known functional structure of the CCM; the objective is structured equation recovery rather than blind discovery of unknown physics.
- Training trajectories are synthetic and are not independent climate-model realizations.
- The initial stability experiments use exact model-generated derivatives, while the noise experiments investigate numerical derivative estimation from imperfect observations.
- The external freshwater forcing is assumed to be known.

The broader motivation is to establish a mathematically reliable framework for physics-informed stability identification that can eventually be investigated using spatially distributed climate-model simulations and observational data.

## Future Directions

Potential extensions include:

- Reducing reliance on prescribed physical feature libraries.
- Improving derivative estimation and sparse regression under observational noise.
- Investigating stability-aware regularization.
- Extending the framework to spatially resolved ocean observations.
- Testing generalization across different climate models and forcing scenarios.
- Applying the methodology to the temperature-extended CCM and comprehensive climate-model simulations.

Ultimately, this work aims to investigate whether physics-informed machine learning can provide interpretable and reliable estimates of changing climate-system stability, offering a complementary approach to conventional early-warning indicators of tipping points.
