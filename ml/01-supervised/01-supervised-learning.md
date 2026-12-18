# Supervised Learning
**Source:** Course 1, Week 1 · **Date:** 2026-12-18

## The idea in my words
Machine learning lets computers learn from data instead of being
explicitly programmed with rules.
Andrew Ng's two main types are supervised and unsupervised learning.
He also mentions recommender systems and reinforcement learning.

**Supervised learning:** we give the model examples with their right answers
(input x and label y). It learns the mapping x → y, then predicts y for new x.

- **Regression:** the output can be any number in a range.
  Example: house price.
- **Classification:** the output is one of a small set of categories,
  even if written as numbers (0, 1, 2).
  Example: tumor is benign or malignant.

## How to tell them apart
Look at the column we want to predict (y):
- any value in a range → regression
- one of a few categories → classification

## Common confusion
The type depends on the output, not the input.
Tumor size is a number, but predicting benign or malignant is classification.
Logistic regression is a classification algorithm despite its name.

## Where I got stuck
I thought regression and classification differ by the type of input data.