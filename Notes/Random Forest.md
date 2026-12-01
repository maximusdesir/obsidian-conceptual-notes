---
type: note
tags:
  - ml
  - model
---
A [[Bagging]] model built from many [[Decision Tree|Decision Trees]]. Each tree trains on a bootstrapped sample *and* only sees a random subset of features at each split, so the trees don't all make the same mistakes.

> Decision trees can do regression or classification, so random forests can too.

Classification takes the majority vote of the trees. Regression takes the average.

Compared to a single tree, it gives up some interpretability for a big drop in [[Variance]].
