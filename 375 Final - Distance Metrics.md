---
class: "[[CPSC 375 - Intro to Data Science & Big Data]]"
professor: "[[Dr. Kanika Sood]]"
topic: Distance Metrics
date: 11/13/2026
tags:
  - lecture-notes
  - CPSC-375
  - Exam
created: 12/17/2026, 20:00
updated: 12/17/2026, 20:00
---
↑ [[CPSC 375 Final Exam Map]] · used by [[375 Final - k-Nearest Neighbors]], [[375 Final - k-Means Clustering]], [[375 Final - Text Processing & TF-IDF]] · lecture notes [[KNN Distance Metrics]]

> [!summary] Lecture Summary
> A distance metric is the formula for how close two points are. kNN and k-means are only as good as the metric you pick: choose one that fits the data (numbers → Euclidean/Manhattan, sets → Jaccard, text → cosine, strings → Hamming).

###  Materials
- [[CPSC375_W08W10_L09_KNN_DistanceMetrics.pdf#page=37|KNN deck p37–52]] · demo **NB10** (my copy)

---

###  Notes
#### <b><u>Why the metric matters</u></b>
- slide 35: predict EVEN/ODD for X=3 with Euclidean → nearest is 2 → "EVEN" ✗. The right "distance" was **parity**, so the metric must fit the problem
- **units matter**: large-valued features (income) swamp small ones (age), so **normalize first** ([[#Min-max normalization]])

#### <b><u>Euclidean distance</u></b> (L2, "as the crow flies")
- $d(a,b)=\sqrt{\sum_i (a_i-b_i)^2}$
- ex (NB9): a=(5,0,−1), b=(7,3,5) → √(4+9+36) = √49 = **7**
- code: `distance.euclidean(a,b)` or `np.linalg.norm(np.array(a)-np.array(b))`

#### <b><u>Manhattan distance</u></b> (L1, "walking only on streets")
- $d(a,b)=\sum_i \lvert a_i-b_i\rvert$
- same ex: 2+3+6 = **11**. Always ≥ Euclidean
- code: `distance.cityblock(a,b)`, `KNeighborsClassifier(metric='manhattan')`

#### <b><u>Jaccard similarity</u></b>
- for **sets**: $J(A,B)=\dfrac{\lvert A\cap B\rvert}{\lvert A\cup B\rvert}$, range 0..1, **higher = more similar**
- Jaccard *distance* = 1 − J. ⚠️ with similarity, the nearest neighbor is the **largest** value
- **slide 47 worked** (train A,B = Vegetarian; C,D = Meat-eater):

| query | vs A | vs B | vs C | vs D | 1-NN |
|---|---|---|---|---|---|
| E={Apple,Tomatoes} | 1/5 | 1/4 | 1/4 | **2/3** | D → Meat-eater |
| F={Yoghurt} | 1/4 | **1/3** | **1/3** | 0 | tie B/C → pick randomly |

- **HW7 P1**: {Soymilk,Apple,Eggs} vs A = 2/5 = **0.4** (highest) → Vegetarian
- union trick: |A∪B| = |A| + |B| − |A∩B|
- code (the NB10 version has a typo `set1(list1)`; this is the fixed one):
```python
def jaccard_sim(a, b):
    a, b = set(a), set(b)
    return len(a & b) / len(a | b)
```

#### <b><u>Cosine similarity</u></b>
- $\cos(A,B)=\dfrac{A\cdot B}{\lVert A\rVert\,\lVert B\rVert}$, where $\lVert A\rVert=\sqrt{\sum A_i^2}$
- 1 = same direction (same mix of words), 0 = nothing shared (for counts it never goes negative)
- **ignores length**: doc A vs A+A (A pasted twice) → Euclidean is big, cosine = 1. That's why we use it for text
- length-normalize each vector (divide by its norm) → cosine = plain dot product
- **slide 32–33 worked** (raw counts affection/jealous/gossip/wuthering): SaS=(115,10,2,0), PaP=(58,7,0,0), WH=(20,11,6,38)
	- normalized SaS=(.996,.087,.017,0), PaP=(.992,.119,0,0), WH=(.447,.245,.134,.849)
	- cos(SaS,PaP) ≈ **0.999** (slide rounds to 0.998), cos(SaS,WH) ≈ **0.469**, cos(PaP,WH) ≈ **0.472**
- code: `cosine_similarity(X)` (sklearn) or `1 - distance.cosine(a,b)` (scipy returns the *distance*)

#### <b><u>Hamming distance</u></b>
- strings of **equal length**: count positions where the characters differ
- "shoe" vs "hose": s/h, h/o, o/s, e/e → **3**. AGTCAA vs GATCAA → **2**

#### <b><u>Custom metric</u></b>
- use domain knowledge, e.g. weight dimension 1 more than dimension 2

#### <b><u>Min-max normalization</u></b>
- $x' = \dfrac{x-\min}{\max-\min}$ → 0..1, **per column**
- slide 28: $55,000 between $1,000 and $100,000 → (55000−1000)/99000 = **0.545**
- HW6 P1: Preg min 1 max 3 → (2−1)/2 = 0.5; BP min 54 max 74 → (70−54)/20 = 0.8
- code: `(df[c]-df[c].min())/(df[c].max()-df[c].min())` or `MinMaxScaler().fit_transform(df)`

---

> [!question] Confusions & Questions
> - Similarity (Jaccard, cosine): bigger = closer. Distance (Euclidean, Manhattan, Hamming): smaller = closer.

### Action Items & Homework
- [ ] Do the "shoe/hose" and E/F Jaccard examples by hand
