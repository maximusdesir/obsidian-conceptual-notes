---
type: note
tags:
  - ml
---
Combining several models into one prediction that's more accurate than any of them alone.

Three main types:
1. [[Bagging]]: same model, trained in parallel on different samples. Lowers [[Variance]].
2. [[Boosting]]: models trained one after another, each fixing the last one's errors. Lowers [[Bias]].
3. [[Stacking]]: different models, with a final model that learns how to combine them.
