# Gradient Descent
**Source:** Course 1, Week 1 · **Date:** 2026-12-28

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

## Simultaneous update
Compute both new values from the old w and b, then assign both:

    temp_w = w - α · ∂J/∂w
    temp_b = b - α · ∂J/∂b
    w = temp_w
    b = temp_b

## Local minima
In complex functions, different starting points can lead to different valleys.
The linear regression cost is a bowl with one bottom, so gradient descent
always reaches it.

## Before vs after the lesson
I guessed the model finds the direction by trying where the cost is lower.
It actually computes the direction from the derivative.

## Intuition (b fixed, J is a U curve)
- **w right of the bottom:** the derivative is positive.
  w - α · (positive) makes w smaller, so it moves left, toward the bottom.
- **w left of the bottom:** the derivative is negative.
  w - α · (negative) makes w larger, so it moves right, toward the bottom.
- **At the bottom:** the derivative is zero, so the step is zero and w stops changing.

**Why subtract:** moving against the slope goes downhill.
Adding the derivative would go uphill and increase the cost.