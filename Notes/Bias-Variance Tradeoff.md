---
type: note
tags:
  - ml
  - statistics
---
The tradeoff between the [[Bias]] and the [[Variance]] of a model. You won't get every prediction right, so the job is finding the sweet spot between the two.

> Finding the sweet spot is mostly about model complexity: feature engineering, hyperparameter tuning, [[Pruning]], etc.

A simple model has high bias and low variance. A flexible one (like a deep [[Decision Tree]]) has low bias and high variance. [[Cross-Validation]] is how you check where you landed.
