# Visualizing the Cost Function
**Source:** Course 1, Week 1 · **Date:** 2026-12-25

## The idea in my words
With b fixed, J(w) is a U-shaped curve.
With w and b together, J(w,b) is a bowl: U-shaped in both directions.

A contour plot is the bowl seen from above, like a topographic map:
- The axes are w and b. Each point is one possible line.
- Each ellipse joins all (w, b) pairs with the same cost.
- The center of the smallest ellipse is the bottom of the bowl: the best w and b.

## Common confusion
- The axes are the parameters w and b, not the data x and y.
- Two points on the same ellipse are different lines with the same cost.
- The best cost is the lowest one, not necessarily zero.
  With noisy data it stays above zero (716 in my API project).