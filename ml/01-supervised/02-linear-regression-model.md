# Linear Regression Model
**Source:** Course 1, Week 1 · **Date:** 2026-12-21

## The idea in my words
Linear regression learns from a training set of inputs x and targets y,
then predicts a number ŷ for a new x.

    training set → learning algorithm → f
    x → f → ŷ

The model for one input variable:

    f_w,b(x) = w * x + b

## Notation
- **x:** input feature
- **y:** target, the true value
- **ŷ (y-hat):** the model's estimate of y
- **m:** number of training examples
- **(x, y):** one training example
- **(x^(i), y^(i)):** the i-th training example. The (i) is an index, not a power.

## Why "univariate"
Uni = one, variate = variable. One input feature x.

## Common confusion
- The model uses y only during training, to learn w and b.
  When predicting, it uses x only.
- The superscript (i) in x^(i) is an index, not an exponent.
- w shows how much ŷ changes when x increases by 1.

## Code
See `02-linear-regression-model.ipynb`