# Companion Guide: Tutorial 6 — Least Mean Squares (LMS)

This guide provides a detailed breakdown of the steps taken in the **Least Mean Squares (LMS)** tutorial for Computational Intelligence.

## Overview
LMS is an iterative technique for training linear models. Unlike the closed-form solution of Linear Least Squares (LLS), LMS finds the best-fit line through **incremental updates**, making it a form of Stochastic Gradient Descent.

---

## Step-by-Step Breakdown

### 1. Imports
*   **What**: Importing `numpy` and `matplotlib.pyplot`.
*   **Why**: NumPy provides the efficient matrix operations required for the LMS update rule, while Matplotlib allows us to visualize the data and the final model.

### 2. Hyperparameters & Input Generation
*   **What**: Setting the learning rate (`eta = 0.01`), number of epochs (`500`), and generating 100 random $x$ values.
*   **Why**: 
    *   **$\eta$ (eta)**: This is the most critical parameter. It determines how much we adjust the weights in response to the error of a single point. Too high, and the model overshoots; too low, and it never converges.
    *   **Epochs**: Since we update incrementally, we need to see the data many times to "nudge" the weights to their optimal values.
    *   **Random Seed**: Ensures the "randomness" is the same every time we run the notebook for reproducibility.

### 3. Defining the Ground Truth (Targets)
*   **What**: Creating an ideal line $d = -3x + 12$ and adding random Gaussian noise.
*   **Why**: In a tutorial, we need a "Ground Truth" to know if our algorithm worked. By adding noise, we simulate real-world sensor data or measurement errors.

### 4. Design Matrix ($\mathbf{X}$)
*   **What**: Concatenating a column of $1$s to our $x$ values.
*   **Why**: A linear model is $d = w_1 x + w_0$. By adding a column of $1$s, we can treat the bias ($w_0$) as just another weight ($w_0 \cdot 1$), allowing us to use a single matrix multiplication $\mathbf{X}\mathbf{w}$ for predictions.

### 5. Weight Initialization
*   **What**: Initializing $\mathbf{w}$ with random values and setting up an error tracker.
*   **Why**: LMS is iterative, so it has to start *somewhere*. Starting with random weights shows that the algorithm can find the truth regardless of its starting point.

### 6. The LMS Algorithm (The "Learning" Step)
*   **What**: A nested loop (epochs $\times$ data points). For each point, calculate the error $e_j = d_j - \text{prediction}$ and update $\mathbf{w} = \mathbf{w} + \eta e_j \mathbf{x}_j$.
*   **Why**: This is the heart of the algorithm. Instead of solving for all points at once (like LLS), we look at one point, see how "wrong" we are, and move the weights slightly in the direction that reduces that error. Repeating this many times eventually settles the weights at the global minimum of the error surface.

### 7. Results and Evaluation
*   **What**: Printing final weights and total squared error.
*   **Why**: This verifies convergence. We compare the recovered weights (should be near $[-3, 12]$) to our ideal parameters. 

### 8. Visual Comparison
*   **What**: Plotting the raw data, the true curve, and the learned (best-fit) curve.
*   **Why**: Visualization is the final "sanity check." If the dashed black line (LMS result) is nearly identical to the dash-dot blue line (True curve), the algorithm has successfully learned the pattern from the noisy data.

