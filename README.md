# Visualizing Linear Regression

Shows how a least-squares line relates to predictions and residuals on held-out synthetic points.

## How it works

1. Generate a noisy straight-line relationship and split the observations.
2. Fit intercept and slope on the training points with NumPy.
3. Plot the line and inspect held-out prediction residuals in a separate panel.

## Run locally

**Stack:** Python, Jupyter Notebook, NumPy, Matplotlib.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook numpy matplotlib
   jupyter notebook linear-regression-visualization-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`linear-regression-visualization-reimplementation.ipynb`](linear-regression-visualization-reimplementation.ipynb): Project notebook.

## Scope

The relationship is generated to illustrate the method, not inferred from real measurements.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
