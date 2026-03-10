# Companion Guide: Tutorial 5 — Linear Least Squares (LLS)

This guide provides a detailed breakdown of the steps taken in the **Linear Least Squares (LLS)** tutorial for Computational Intelligence.

## Overview
LLS is a mathematical approach to find the "best-fit" line for a set of data points by minimizing the sum of the squares of the vertical deviations (residuals) between each data point and the line. Unlike iterative methods (like LMS), LLS provides an **exact analytical solution** using matrix algebra.

---

## Step-by-Step Breakdown

### 1. Imports
*   **What**: Importing `numpy` for matrix math and `matplotlib.pyplot` for visualization.
*   **Why**: LLS relies heavily on linear algebra (inverting matrices, dot products), which NumPy handles efficiently.

### 2. Generating Input Data
*   **What**: Creating 100 random $x$ values between 0 and 10 using `np.random.rand`.
*   **Why**: We need a spread of data points to test if our model can find the underlying trend. We use a **random seed** to ensure the results are identical every time you run the code.

### 3. Creating Noisy Target Data
*   **What**: We define a "true" line ($d = -3x + 12$) and add random **Gaussian noise**.
*   **Why**: In the real world, data is never perfectly on a line. Adding noise allows us to test if the LLS algorithm is robust enough to "see through" the noise and find the original line.

### 4. Data Visualization
*   **What**: A simple scatter plot of our points.
*   **Why**: It's essential to look at your data first. If the points don't look even remotely linear, LLS is probably the wrong tool!

### 5. The Design Matrix ($\mathbf{X}$) & Weights ($\mathbf{w}$)
*   **What**: 
    1.  Create a column of $1$s and attach it to our data.
    2.  Calculate $\mathbf{w} = \mathbf{X}^{+} \mathbf{d}$ using `np.linalg.pinv`.
*   **Why**: 
    *   **The Column of Ones**: This allows the model to calculate the **intercept** ($12$). Without it, the line would be forced to go through the origin $(0,0)$.
    *   **Pseudoinverse**: Since we have more equations (100 points) than unknowns (2 weights), we can't find a perfect inverse. The **Moore-Penrose pseudoinverse** finds the "best possible" solution that minimizes the error.

### 6. Fitting Error
*   **What**: Calculating $(Xw - d)^T (Xw - d)$.
*   **Why**: This number tells us how much "residual" error remains. Because we added noise, this will never be zero, but it should be a relatively low number for a good fit.

### 7. Results & Visualization
*   **What**: Drawing the line recovered by LLS (dashed black) over our original points.
*   **Why**: This is the ultimate proof. If the line passes through the center of the cloud of points, the math worked correctly.

---

## Comparison: LLS vs. LMS
*   **LLS (this tutorial)**: Computes the answer in one big matrix operation. It is fast and exact for small problems.
*   **LMS (Tutorial 6)**: Updates the weights one point at a time. It is slower but can handle massive datasets that are too large for computer memory to process all at once.
