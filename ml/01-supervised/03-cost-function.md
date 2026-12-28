# Cost Function
**Source:** Course 1, Week 1 · **Date:** 2026-12-23

## The idea in my words
The cost function measures how well a given w and b fit the training data.
It returns one number: the smaller it is, the better the line.

    J(w,b) = 1/(2m) * Σ_{i=1}^{m} ( f_w,b(x^(i)) - y^(i) )^2

The goal of training: find the w and b that make J as small as possible.

## Why each part
- **f_w,b(x^(i)) - y^(i):** the error for one example.
- **Square:** removes the sign so errors don't cancel,
  and penalizes large errors much more than small ones.
- **Sum over all examples:** the total error of the line.
- **Divide by m:** the average, so the cost doesn't grow just because
  there is more data.
- **Extra 1/2:** cancels the 2 from the derivative later.
  It doesn't change which w and b are best.

## Why we can't just add the errors
Errors of -20, +40 and -20 add up to 0, but the line is not perfect.
Positive and negative errors cancel each other.

## Intuition
With b fixed, plotting J against w gives a U-shaped curve.
Each w is a different line. The best w is at the bottom of the U.

## Common confusion
- The cost function does not find w and b. It only measures them.
  The learning algorithm (gradient descent) does the search.
- We don't want small w and b. We want the w and b that give the smallest cost.

## Code
Loop version with tests, and the cost curve:
[ml-from-scratch / univariate linear regression](https://github.com/ZaidAlhassnawi/ml-from-scratch/blob/main/01-univariate-linear-regression/linear_regression.ipynb)