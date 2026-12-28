# ML from Scratch

Machine learning models built step by step with NumPy only, before using any library.
Each project explains the idea, the math, the code, and what I learned.

## Projects

| # | Project | Status |
|---|---|---|
| 1 | [Univariate linear regression](01-univariate-linear-regression/linear_regression.ipynb) | Model and cost function done. Gradient descent next |
| 2 | Multiple linear regression | Planned |
| 3 | Logistic regression with regularization | Planned |

## 1. Univariate linear regression

**Problem:** predict an API's response time from the size of the request.

**The idea:** linear regression learns a straight line $f_{w,b}(x) = wx + b$ from examples.
To compare lines, the cost function measures the average squared error between predictions and targets.
Squaring stops positive and negative errors from cancelling and makes large errors count more.
The best line is the one with the lowest cost.

**Data:** synthetic, generated from response time = 0.8 × size + 50 plus noise,
so the result can be checked against known values.

## How to run

```
pip install numpy matplotlib
```

Open a notebook in Jupyter or VS Code and run all cells.

## License

[MIT](LICENSE)
