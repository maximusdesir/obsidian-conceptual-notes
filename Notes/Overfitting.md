---
type: note
tags:
  - ml
---
When a model learns the noise in the training data along with the signal. Training accuracy looks great, test accuracy doesn't.

It's the high [[Variance]] side of the [[Bias-Variance Tradeoff]].

Ways to fight it:
- [[Cross-Validation]] to catch it
- [[Pruning]] or limiting depth on a [[Decision Tree]]
- Averaging many models with [[Bagging]]
