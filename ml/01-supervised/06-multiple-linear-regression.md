# Multiple Linear Regression
**Source:** Course 1, Week 2 · **Date:** 2027-01-02

## The idea in my words
Instead of one input, the model uses n features, and each feature has its own weight.

    f(x) = w1·x1 + w2·x2 + ... + wn·xn + b
    f(x) = w · x + b            (vector form: dot product)

- **w:** a vector of n weights, one per feature. w_j = how much y changes when feature j grows by 1, with the others fixed.
- **x:** a vector of n features for one example.
- **b:** one number (scalar). There is one starting point, added once after the dot product.

## Notation
- **n:** number of features (columns). **m:** number of examples (rows).
- **x^(i):** the whole feature vector of example i (row i).
- **x_j^(i):** feature j of example i. Example: x_2^(3) is feature 2 of row 3.

## Vectorization
Replace loops with operations on whole arrays.

    # loop over features (n, not m)
    f = 0
    for j in range(n):
        f += w[j] * x[j]
    f += b                     # b once, after the loop

    # vectorized
    f = np.dot(w, x) + b

Same result, much faster: NumPy runs compiled code that processes many numbers
in parallel on the hardware, instead of one Python step at a time.
Dot product = multiply element by element, then sum.

## Gradient descent with n features
Repeat, updating all w_j and b simultaneously:

    w_j = w_j - α · (1/m) Σ_{i=1}^{m} (f(x^(i)) - y^(i)) · x_j^(i)     for j = 1..n
    b   = b   - α · (1/m) Σ_{i=1}^{m} (f(x^(i)) - y^(i))

What changed from one feature:
- The prediction f(x^(i)) now uses all features (dot product).
- Each w_j multiplies the same error by **its own feature** x_j^(i).

## Normal equation
Solves for w and b directly with linear algebra, without iterations.
- Works only for linear regression; it does not generalize to other algorithms.
- Slow when n is large.
- Libraries may use it internally. Gradient descent is the general method.

## Mistakes in recall
- I wrote the vector form as a loop over m (examples). The loop is over n (features),
  it must accumulate with +=, and b is added once after it.
- In the update rule I mixed the general rule (w_j = w_j - α · ∂J/∂w_j) with the
  computed derivative, wrote w1 on the right side instead of w_j, and gave the
  prediction and the target a feature index. The prediction f(x^(i)) uses the whole
  row, and y^(i) has one value per example.