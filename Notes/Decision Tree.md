---
type: note
tags:
  - ml
  - model
---
A model that splits the data with a series of yes/no questions. It works for both [[Regression]] and [[Classification]].

## Gini impurity
A leaf is **impure** when the samples in it don't all share the same label. Gini impurity puts a number on that:

$$
G = 1 - \sum_{i=1}^{n} p_i^2
$$

Other options are entropy and classification error, but Gini is the most common and the easiest to reason about.

## Preventing overfitting
A tree left alone will keep splitting until every leaf is pure, which is textbook [[Overfitting]]. Two fixes:
1. [[Pruning]]
2. Limiting how the tree grows (max depth, min samples per leaf). Tune these with [[Cross-Validation]].

**Related**: [[Random Forest]] · [[StatQuest - Decision and Classification Trees]]
