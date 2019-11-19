# Objective

The goal of this project is to develop an R package to help assess prognostic model performance through time. This might help enable a more common framework for risk model validation.

# Overview

**survpm** is focused on assessing how well a model for future risk of a single endpoint (survival analysis) or multiple causes (competing risks) works. It will implement methods to assess

1. Calibration. That is, whether the observed risk matches the expected risk; and
2. Discrimination. That is, how well the risk model rank orders individuals.

# Current version

The current version focuses on assessment of calibration, and uses and implements methods from https://arxiv.org/abs/1907.02829 . In particular **hazard-based methods for expected risk**. Being:

1. Exact Poisson tests for the total observed to expected (calibration in the large)
2. Poisson regression of the calibration slope of observed to expected risk
3. Poisson regression analysis of risk subgroups
4. Poisson regression analysis of loss in calibration through time
5. Graphical methods to assess calibration through time

# Future work

Future work will focus on:

- Speeding up the assessment of calibration through time. A for loop in the function `tdepcal` is the current rate limiting step.
- Extending the `summary()` function
- Adding in the ability to assess crude risk
- Adding in the ability to assess net risk
- Adding in tests for discrimination


