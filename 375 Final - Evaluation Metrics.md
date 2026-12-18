---
class: "[[CPSC 375 - Intro to Data Science & Big Data]]"
professor: "[[Dr. Kanika Sood]]"
topic: Evaluation Metrics
date: 12/02/2026
tags:
  - lecture-notes
  - CPSC-375
  - Exam
created: 12/17/2026, 20:00
updated: 12/17/2026, 20:00
---
↑ [[CPSC 375 Final Exam Map]] · evaluates [[375 Final - k-Nearest Neighbors]] and [[375 Final - k-Means Clustering]] · code [[375 Final - Code Cookbook#3. Evaluation metrics]]

> [!summary] Lecture Summary
> Compare predictions with the ground truth on **test** data. The confusion matrix counts TP/FP/FN/TN, and every metric comes from those 4 numbers. Accuracy can be misleading when classes are imbalanced, so also report precision, recall and F1.

###  Materials
- [[CPSC375_W13_L11_EvaluationMetricsClassification.pdf|Eval deck p1–18]] · demo **NB12** (credit-risk KFold + metrics), **NB11** end (`ConfusionMatrixDisplay`)

---

###  Notes
#### <b><u>Confusion matrix</u></b>
- slide-5 layout (positive first):

| Actual \ Predicted | **Pos** | **Neg** | |
|---|---|---|---|
| **Pos** | TP | FN | P = TP+FN |
| **Neg** | FP | TN | N = FP+TN |

- **sklearn / pandas layout** (`confusion_matrix(y_test, y_pred)`): rows = actual, cols = predicted, labels sorted → for 0/1: `[[TN, FP],[FN, TP]]`
	- ⚠️ with string labels, sorting is alphabetical: 'High' < 'Low' and 'B' < 'M'. Force the order with `labels=['neg','pos']`
- True/False = did the prediction match? Positive/Negative = what was **predicted**
	- FP = predicted positive but actually negative (false alarm) · FN = predicted negative but actually positive (missed)

#### <b><u>Formulas</u></b>
| Metric | Formula | Meaning |
|---|---|---|
| Accuracy | (TP+TN)/All | % correct |
| Error rate | (FP+FN)/All = 1 − acc | % wrong (`zero_one_loss`) |
| Precision | TP/(TP+FP) | of predicted positives, how many are real |
| Recall = Sensitivity = TPR | TP/(TP+FN) = TP/P | of real positives, how many we caught |
| Specificity = TNR | TN/(TN+FP) = TN/N | of real negatives, how many we caught |
| F1 (F-measure) | 2·P·R/(P+R) | harmonic mean of P and R |

#### <b><u>Slide 14 worked</u></b> (cancer=yes is positive)
- TP 90, FN 210, FP 140, TN 9560, All 10000
- precision 90/230 = **39.13%** · recall 90/300 = **30%** · specificity 9560/9700 = **98.56%** · accuracy 9650/10000 = **96.5%**
- F1 = 2(.3913)(.30)/(.6913) = **0.340**. Accuracy looks great but the model misses 70% of cancers

#### <b><u>Class imbalance and the silly classifier</u></b>
- if only 5% are positive, "always predict negative" scores 95% accuracy. Accuracy is dominated by the larger class
- **HW7 P4** (breast cancer, Malignant = positive, 239 M / 444 B, n=683):

| | Acc | Err | Prec | Recall | F1 |
|---|---|---|---|---|---|
| k-means (TP219 FN20 FP7 TN437) | .960 | .040 | .969 | .916 | .942 |
| silly "always Malignant" (TP239 FP444) | .350 | .650 | .350 | **1.0** | .518 |
- an always-positive model gets recall = 1 for free, so precision/F1 expose it. An always-negative model gets precision undefined (0/0) and recall = 0

#### <b><u>Choosing test data</u></b>
- **holdout**: random split, e.g. 2/3 train and 1/3 test → `train_test_split(X, y, test_size=0.33)`
- **random sampling**: repeat the holdout n times and average the accuracies
- **k-fold CV**: split into k equal folds; each fold is the test set once; average the k scores → `KFold(n_splits=k, shuffle=True)`
- **leave-one-out**: k = n (one point tested each round)
- NB12 demo: 6 rows, `KFold(n_splits=5)` → 5 train / 1 test per fold (the last fold has the leftover). 1-NN predicted 'Low' → acc 0, 2-NN predicted 'High' → acc 1, precision/recall with `pos_label='High'`

#### <b><u>Evaluating clusters with a confusion matrix</u></b>
- k-means cluster IDs are **arbitrary** (cluster 0 might be "malignant"). Build the contingency table, then **map each cluster to the class that dominates it** before computing TP/FP
- NB11: iris true labels vs 4 k-means clusters → 4×4 table where each row's 50 points spread across the clusters (setosa all in one cluster)

---

> [!question] Confusions & Questions
> - When labels are strings, sklearn `precision_score` needs `pos_label='...'`, or it errors.
> - Always write which class you called **positive** at the top of your answer.

### Action Items & Homework
- [ ] Redo slide-14 numbers by hand
