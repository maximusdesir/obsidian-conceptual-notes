---
type: note
tags:
  - statistics
  - ml
---
Variance is how much a model's predictions change when you train it on a different sample of the data.

- High variance: the model memorized the training set. This is [[Overfitting]].
- Low variance: the model is stable and predicts about the same on new data.
	- Unless it's *too* low. Then you usually get high [[Bias]] and underfitting.

[[Bagging]] is one of the main ways to bring variance down.
