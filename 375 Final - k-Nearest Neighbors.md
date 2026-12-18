---
class: "[[CPSC 375 - Intro to Data Science & Big Data]]"
professor: "[[Dr. Kanika Sood]]"
topic: k-Nearest Neighbors
date: 11/06/2026
tags:
  - lecture-notes
  - CPSC-375
  - Exam
created: 12/17/2026, 20:00
updated: 12/17/2026, 20:00
---
↑ [[CPSC 375 Final Exam Map]] · uses [[375 Final - Distance Metrics]] · graded with [[375 Final - Evaluation Metrics]] · code [[375 Final - Code Cookbook#2. kNN]] · lecture notes [[KNN Distance Metrics]]

> [!summary] Lecture Summary
> kNN is supervised, **instance-based (lazy)** learning. Training just stores the data. To predict, find the k closest training points and take a **majority vote** (classification) or the **mean** (regression).

###  Materials
- [[CPSC375_W08W10_L09_KNN_DistanceMetrics.pdf#page=18|KNN deck p18–34]] · demos **NB9** (iris kNN) and **NB10** (regressor, MinMaxScaler)

---

###  Notes
#### <b><u>Vocabulary</u></b>
- **features / feature vector** = input columns; **label / class** = output column (HW6 1a: "HasDiabetes is the class variable")
- **supervised** = has labels. Split into train (features + labels) and test (features, with labels held back to check)
- **model-based** learning (linear regression, decision trees, NNs) builds an equation. **Instance-based** learning (kNN) builds no model

#### <b><u>Algorithm</u></b>
1. choose k (and a distance metric)
2. compute the distance from the query to **every** training point
3. sort ascending and take the k nearest
4. classification → **majority class** · regression → **mean** of their y (`KNeighborsRegressor`)

#### <b><u>Hand-calc recipe</u></b>
1. if asked, normalize each column with min-max (compute min/max over the given table, query row included if it's in the table, like HW6)
2. make a table: row | per-feature diffs | distance | class
3. circle the smallest k → vote
4. **HW6 P1 answer** (query Preg=2, BP=70): Row1 is nearest in all 4 cases (Euclid orig 4, Euclid norm 0.2, Manh orig 4, Manh norm 0.2) → **No**

#### <b><u>Choosing k</u></b>
- found **experimentally**: for k = 1, 2, 3, …, compute the test error rate and pick the minimum (the "elbow" of error vs k)
- 2 classes → use **odd k** to avoid ties
- small k = noisy/overfit; large k = smooth, but too large just predicts the majority class
- HW6: k=1 → 84 errors, k=5 → 63, k=11 → 58 → best = **11** of those tried
- NB10 regressor: k=6 with 6 training points → every prediction = the mean of all y (64.83). Too-big k flattens everything

#### <b><u>Normalization</u></b>
- units matter → large features dominate → min-max each column to 0..1 (see [[375 Final - Distance Metrics#Min-max normalization]])

#### <b><u>Curse of dimensionality</u></b>
- with many features (e.g. 20, only 3 relevant), irrelevant ones dominate the distance
- in very high dimensions all pairwise distances look alike → "closeness" stops meaning anything
- fix = **dimensionality reduction**: drop irrelevant variables, e.g. rank them by a one-at-a-time linear fit with the class (can miss pairs that only matter together)
- HW6 2g: more features does **not** always lower the error, because noisy features hurt the distance

#### <b><u>Pros / Cons</u></b>
| Advantages | Disadvantages |
|---|---|
| training is very fast (just store the data) | **slow at query time**: all the work happens at prediction |
| learns complex target functions | fails as dimensions grow |
| simple, no model assumptions | needs normalization + a good metric + choice of k |
- use it when instances are points in a vector space and there's **lots of training data**

---

> [!question] Confusions & Questions
> - "Error rate" in HW6 = **count** of misclassifications. On the exam give both the count and the fraction (count / n_test) to be safe.

### Action Items & Homework
- [ ] Re-run HW6 P2 code from the Cookbook template
