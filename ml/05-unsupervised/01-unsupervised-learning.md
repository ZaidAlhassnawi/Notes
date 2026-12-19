# Unsupervised Learning
**Source:** Course 1, Week 1 · **Date:** 2026-12-19

## The idea in my words
The model gets input data x without labels y.
It finds patterns or structure in the data on its own.

## Types
- **Clustering:** groups similar data points together.
  Example: grouping news articles about the same story, or customers
  with similar behavior.
- **Anomaly detection:** finds unusual data points.
  Example: detecting fraud in financial transactions.
- **Dimensionality reduction:** compresses data into fewer numbers
  while losing as little information as possible.

## Why it matters
Labels are often missing or expensive to create.
Unsupervised learning still extracts value from unlabeled data.

## When to use
- We have no labels (no y).
- We want to explore data and discover groups or patterns we didn't know about.

## Common confusion
Clustering vs classification: both put data into groups.
- Classification: the groups are known in advance, and we have labeled examples.
- Clustering: the groups are not known, and the model discovers them.

## Connections
Supervised learning learns x → y.
Unsupervised learning has only x, so it learns the structure of x itself.