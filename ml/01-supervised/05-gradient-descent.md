# Gradient Descent
**Source:** Course 1, Week 1 · **Dates:** 2026-12-28 to 2027-01-01
**Project:** [ml-from-scratch / 01-univariate-linear-regression](https://github.com/ZaidAlhassnawi/ml-from-scratch/tree/main/01-univariate-linear-regression)

## The idea in my words
Gradient descent is a general algorithm to minimize a function.
Here it minimizes the cost J(w,b).

Start from some w and b (often 0). At each step, move in the direction where
the cost goes down fastest. Repeat until w and b stop changing (convergence).

    w = w - α · ∂J(w,b)/∂w
    b = b - α · ∂J(w,b)/∂b

## Parts
- **α (learning rate):** a small positive number, usually between 0 and 1.
- **Derivative ∂J/∂w:** gives the direction, and how steep the cost is there.
- **Step size:** α times the derivative, so it changes from point to point.
- **=:** assignment, not a math equation.

## Intuition (b fixed, J is a U curve)
- **w right of the bottom:** the derivative is positive.
  w - α · (positive) makes w smaller, so it moves left, toward the bottom.
- **w left of the bottom:** the derivative is negative.
  w - α · (negative) makes w larger, so it moves right, toward the bottom.
- **At the bottom:** the derivative is zero, so the step is zero and w stops changing.

**Why subtract:** moving against the slope goes downhill.
Adding the derivative would go uphill and increase the cost.

## Simultaneous update
Compute both new values from the old w and b, then assign both:

    temp_w = w - α · ∂J/∂w
    temp_b = b - α · ∂J/∂b
    w = temp_w
    b = temp_b

In code, computing both derivatives first and then updating is enough:

    dj_dw, dj_db = compute_gradient(x, y, w, b)   # both from the old w and b
    w -= alpha * dj_dw
    b -= alpha * dj_db

## Learning rate
- **Too small:** tiny steps. It still reaches the minimum, but slowly.
- **Too large:** overshoots the minimum. It may never converge, and the cost can grow (diverge).
- **Fixed α still converges:** near the bottom the derivative shrinks, so the steps shrink too.

**Why divergence explodes:** each step overshoots and lands farther on the other side.
A larger distance means a larger derivative, so the next step is larger still.
w jumps from side to side, flipping sign and growing each time.

## Gradient descent for linear regression
    ∂J/∂w = (1/m) Σ (f(x^(i)) - y^(i)) · x^(i)
    ∂J/∂b = (1/m) Σ (f(x^(i)) - y^(i))
- The sum runs from i=1 to m: average the error over all examples.
- The only difference: ∂J/∂w multiplies each error by x^(i).
- Why 1/m and not 1/(2m)? Differentiating the square brings down a 2 that cancels.
- We differentiate J (the cost), not f. f = wx + b is inside J.

## Why it always works here
The squared error cost is **convex**: a bowl with a single global minimum,
so there is no wrong local minimum to get stuck in.

## Batch
Each step uses **all m training examples** (rows), not a subset.

## What I found in the project
- **α depends on the data:** with x between 10 and 500, α = 1e-5 worked,
  1e-7 was slow, and 3e-5 diverged. The usual 0.001 to 0.1 would explode here.
- **A flat cost curve is not convergence.** After 1000 steps the cost was about 713,
  but the hidden rule (w=0.8, b=50) costs about 267, and ∂J/∂b was still about -16.
- **Why b got stuck:** ∂J/∂w is multiplied by large x values and ∂J/∂b is not.
  An α small enough for w is far too small for b, so b moved only about 0.00016 per step.
  This is the problem feature scaling solves.
- **How to check convergence:** look at the gradient, not the curve. Near zero means a minimum.

## Mistakes I made
- **Subtracting y twice:** I stored the error in a variable named like the prediction (f_wb),
  then wrote (f_wb - y) again. A clear name (`err`) and a test with a known answer caught it.
- **Mixing up the test and the training:** tests check `compute_gradient` on tiny data with
  known answers. `gradient_descent` returns trained w and b, not gradients.
- **A label that lies:** I plotted the same history in both charts with different α labels.
  In a research plot, always check that the data matches the label.

## Before vs after the lesson
I guessed the model finds the direction by trying where the cost is lower.
It actually computes the direction from the derivative.