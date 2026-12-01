---
type: note
tags:
  - ml
  - model
---
Bagging (bootstrap aggregating) is an [[Ensemble Learning]] method. It trains the same kind of model **in parallel** on different bootstrapped samples of the data and averages the results.

## Bootstrapping
Randomly draw rows from the dataset *with replacement* until you have a sample the same size as the original. Some rows show up twice, some not at all.
- About 1/3 of the rows end up left out. That's the **out-of-bag** set, and it doubles as a free test set.

Averaging many models trained this way lowers [[Variance]] without adding much [[Bias]].

Most common use: [[Random Forest]].
