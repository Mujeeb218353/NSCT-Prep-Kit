# Artificial Intelligence

[← Home](../README.md) · Part A weight: **7.5%**

## Checklist

- [ ] Uninformed and informed search
- [ ] Heuristics and local search
- [ ] Minimax and alpha-beta
- [ ] Knowledge representation
- [ ] Learning from examples
- [ ] Neural networks
- [ ] NLP basics
- [ ] Python

## Quick notes

- A* uses f = g + h; with an admissible heuristic (never overestimates), tree search is optimal.
- Alpha-beta gives the same result as minimax with fewer nodes.
- Precision = TP/(TP+FP). Recall = TP/(TP+FN).
- Overfitting: high training score, poor test score.

## Common traps

- Accuracy misleads on imbalanced data
- Hill climbing can stick at local maxima
- Never tune on the test set

## Practice

**Q1. TP=8, FP=2, FN=8. Precision and recall?**

- A) 0.8, 0.5
- B) 0.5, 0.8
- C) 0.8, 0.8
- D) 0.5, 0.5

<details><summary>Answer</summary>

**A.** 8/10 and 8/16.

</details>

**Q2. An admissible heuristic:**

- A) Never overestimates
- B) Always equals zero
- C) Never underestimates
- D) Is random

<details><summary>Answer</summary>

**A.** This is what A* optimality relies on.

</details>

**Q3. A linear activation in every layer makes a deep network:**

- A) Non-linear
- B) Equivalent to one linear layer
- C) A decision tree
- D) Unsupervised

<details><summary>Answer</summary>

**B.** Composed linear maps are linear.

</details>

**Q4. Grouping unlabeled customers is:**

- A) Regression
- B) Classification
- C) Clustering
- D) Reinforcement

<details><summary>Answer</summary>

**C.** No labels are given.

</details>

## Resources

- [Google ML Crash Course](https://developers.google.com/machine-learning/crash-course)
- [Kaggle Learn](https://www.kaggle.com/learn)
- [Practice MCQs](https://nsctexam.com/nsct-mcqs/ai-ml/)
