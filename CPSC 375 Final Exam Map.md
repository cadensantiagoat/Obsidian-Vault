---
class: "[[CPSC 375 - Intro to Data Science & Big Data]]"
professor: "[[Dr. Kanika Sood]]"
topic: Final Exam Map
date: 12/18/2026
tags:
  - lecture-notes
  - CPSC-375
  - Exam
created: 12/17/2026, 20:00
updated: 12/17/2026, 20:00
---

> [!summary] Final Exam: Fri 12/18, 3:00–4:50 PM, EC 034, on Canvas
> Covers only what came **after the midterm**: distance metrics → kNN → evaluation metrics → k-means → text/tf-idf. Open notes + open code, **no internet** except Canvas and the textbook. So open this note, **Colab with your copies**, and the PDFs *before* it starts.

###  Materials
- ![[CPSC375_FinalExamStudyGuide_Fall2026.pdf]]
- Slides: [[CPSC375_W08W10_L09_KNN_DistanceMetrics.pdf|KNN deck]] · [[CPSC375_W12_L10_k-means-clustering.pdf|k-means deck]] · [[CPSC375_W13_L11_EvaluationMetricsClassification.pdf|Eval deck]] · [[CPSC375_W14_L13_TextAnalysis-Classification.pdf|Text deck]]
- My copies of the in-class demos (Google Drive → My Drive):
	- **NB9** `Copy of ProfSoodW10L10NB9-knn` → [Colab](https://colab.research.google.com/drive/1WUcYmaPx74s_Ygi3InDBYBMWRAXEKZMI)
	- **NB10** `Copy of ProfSoodW11L10NB10-KNN_DistanceMetrics` → [Colab](https://colab.research.google.com/drive/1Qag2U3m38H0zzMvj6J5nSs2SuzOBKykB)
	- **NB11** `Copy of ProfSoodW12L11NB11-KMeanClustering` → [Colab](https://colab.research.google.com/drive/1tVDfQEQah29pMYSh4mkXqP7S7G0VagA_)
	- **NB12** `Copy of ProfSoodW13L12NB12-EvaluationMetrics` → [Colab](https://colab.research.google.com/drive/1jf3BIamNP4ePs7Tr5hI6Jxo1dRUzJLaE)
	- ⚠️ No text-classification demo was posted. The text code in [[375 Final - Code Cookbook#5. Text]] is built from slides 18–20 and tested.
- Homework (the study guide calls this the best prep): `CPSC-375/Homework_6_KNN/Homework6_udpated.ipynb`, `CPSC-375/Homework_7_KNN_EvaluationMetrics/Homework7.ipynb`

---

###  Mind Map
```mermaid
mindmap
  root((CPSC 375 Final))
    Distance Metrics
      Euclidean L2 sqrt of sum sq
      Manhattan L1 sum of abs
      Jaccard  overlap / union
      Cosine  A·B / norms
      Hamming  char mismatches
      Normalize first  min-max
    kNN classifier
      lazy, instance based
      pick k by test error, odd k
      majority vote / mean for regression
      curse of dimensionality
    Evaluation
      Confusion matrix TP FP FN TN
      Accuracy, Error
      Precision, Recall, F1
      class imbalance trap
      holdout and k-fold CV
    k-means
      assign to nearest center
      center = mean of members
      seeds random / furthest / k-means++
      converges to LOCAL min
      pros and cons
    Text
      lowercase, stop words, stemming
      bag of words, term-doc matrix
      tf, idf, tf-idf
      cosine sim for docs
      word clouds
```
> In Obsidian, the **Graph view** (`Cmd+G`) and this note's **backlinks** panel draw the same map from the links below.

---

###  0. Triage: what kind of question is it?
| Question says… | Type | Go to |
|---|---|---|
| "distance between", "nearest neighbor", "1-NN", "normalize/scale" | hand calc | [[375 Final - Distance Metrics]] → [[375 Final - k-Nearest Neighbors#Hand-calc recipe]] |
| "sets", "{Apple, …}", "items in common" | Jaccard | [[375 Final - Distance Metrics#Jaccard similarity]] |
| "KNeighborsClassifier", "error rate", "best k", "train first N rows" | code | [[375 Final - Code Cookbook#2. kNN]] |
| "confusion matrix", "TP/FP", "precision/recall/F" | hand calc or code | [[375 Final - Evaluation Metrics]] · [[375 Final - Code Cookbook#3. Evaluation metrics]] |
| "silly / always-positive classifier", "imbalanced" | concept + calc | [[375 Final - Evaluation Metrics#Class imbalance and the silly classifier]] |
| "initial centers", "furthest/farthest", "first iteration", "new centers" | hand calc | [[375 Final - k-Means Clustering#Hand-calc recipe]] |
| "cluster the data", "KMeans", "kmeans2", "nstart/n_init" | code | [[375 Final - Code Cookbook#4. k-means]] |
| "advantages/disadvantages of k-means" | concept | [[375 Final - k-Means Clustering#Strengths vs weaknesses]] |
| "stop words", "stemming", "lowercase", "word cloud" | concept / code | [[375 Final - Text Processing & TF-IDF#Preprocessing]] |
| "tf", "idf", "tf-idf", "term-document matrix", "bag of words" | hand calc / code | [[375 Final - Text Processing & TF-IDF]] · [[375 Final - Code Cookbook#5. Text]] |
| "how similar are the documents", "cosine" | hand calc / code | [[375 Final - Distance Metrics#Cosine similarity]] |

###  Exam-day workflow for coding questions
1. Open a **new** Colab notebook and paste the **setup cell** from [[375 Final - Code Cookbook#0. Setup cell (paste first)]].
2. If they give a CSV, use the upload cell, then `df.head()`, `df.shape`, `df.columns` **before** anything else.
3. Find the matching recipe in the Cookbook, swap in the column names, and run it.
4. For each answer, write down **the number and the code** (HWs graded both).

###  Formula strip (all in one place)
| | Formula |
|---|---|
| Euclidean | $\sqrt{\sum (a_i-b_i)^2}$ |
| Manhattan | $\sum \lvert a_i-b_i\rvert$ |
| Jaccard sim | $\lvert A\cap B\rvert / \lvert A\cup B\rvert$ (distance = 1 − sim) |
| Cosine sim | $A\cdot B / (\lVert A\rVert\,\lVert B\rVert)$ |
| Min-max | $(x-\min)/(\max-\min)$ |
| Accuracy / Error | $(TP+TN)/All$ / $(FP+FN)/All = 1-\text{acc}$ |
| Precision / Recall | $TP/(TP+FP)$ / $TP/(TP+FN)$ |
| F1 | $2PR/(P+R)$ |
| Specificity | $TN/(TN+FP)$ |
| k-means center | mean of each coordinate of the cluster's points |
| k-means loss | $\sum$ (squared distance of each point to its center) |
| tf (slide 33 style) | count of t in d / total words in d |
| idf | $\ln(N/df_t)$ (slide 13 uses natural log: N=1M, df=1 → 13.8) |
| tf-idf | tf × idf |

---

> [!question] Confusions & Questions
> - Which log for idf? Slides use **ln**. If a question uses log10, say which one you used.
> - In sklearn, **rows = actual, cols = predicted**, and the positive class is the **2nd label** → `[[TN, FP],[FN, TP]]`. The slide-5 table puts positives first. Always label your table.

### Action Items & Homework
- [ ] Open all 4 Colab copies once tonight (so they're in Recent)
- [ ] Redo HW6 P1 and HW7 P2 by hand without looking
- [ ] Paste the Cookbook setup cell into a scratch Colab and run it once
