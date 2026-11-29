# Assignment 03 · Feature scaling and numerical stability

The notebook builds a synthetic polynomial design matrix with columns `1`, `x`, and `x²`. It compares the unscaled design with z-score and min–max versions of `x`. The experiment compares singular values, condition numbers, and the sensitivity of fitted coefficients to a small perturbation of the response.

- **Z-score scaling** centers `x` and divides by its standard deviation.
- **Min–max scaling** maps the observed range of `x` to `[0, 1]`.
- **Least-squares solvers** compare an SVD-based fit with a normal-equations fit. Forming `XᵀX` squares the two-norm condition number in exact arithmetic for a full-rank design.

In this example both transformations improve conditioning, with the lower condition number achieved by the z-score design. Both scale estimates are sensitive to extreme values. Coefficients use different bases after transformation, so the notebook compares perturbations within each basis and uses fitted values for a common-scale view.

[Runnable notebook](scaling-condition-number.ipynb) · [Persian notebook output](notebook-output-fa.pdf) · [Persian conclusions](conclusions-fa.pdf)
