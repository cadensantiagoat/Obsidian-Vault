---
class: "[[CPSC 375 - Intro to Data Science & Big Data]]"
professor: "[[Dr. Kanika Sood]]"
topic: k-Means Clustering
date: 11/23/2026
tags:
  - lecture-notes
  - CPSC-375
  - Exam
created: 12/17/2026, 20:00
updated: 12/17/2026, 20:00
---
↑ [[CPSC 375 Final Exam Map]] · uses [[375 Final - Distance Metrics#Euclidean distance]] · evaluated with [[375 Final - Evaluation Metrics#Evaluating clusters with a confusion matrix]] · code [[375 Final - Code Cookbook#4. k-means]]

> [!summary] Lecture Summary
> Clustering is **unsupervised**: no labels, just group similar points. k-means repeats two steps, (1) assign each point to its nearest center and (2) move each center to the mean of its points, until nothing changes. It always converges, but only to a **local** minimum that depends on the starting seeds.

###  Materials
- [[CPSC375_W12_L10_k-means-clustering.pdf|k-means deck p4–64]] · demo **NB11** (scipy `kmeans2`, sklearn `KMeans`, plotnine centers, confusion matrix)

---

###  Notes
#### <b><u>Supervised vs unsupervised</u></b>
- kNN = supervised (labels known). k-means = unsupervised (labels ignored, "clustering")
- goal: points in a cluster are similar to each other and different from other clusters

#### <b><u>Algorithm</u></b>
1. user picks **k**
2. pick k initial centers (seeds)
3. **assign**: each point goes to the closest center (Euclidean)
4. **update**: each center = the **mean** of the points it owns (average x, average y, …)
5. repeat 3–4 until it **stops**: a fixed number of iterations, OR assignments unchanged, OR centers unchanged

#### <b><u>Hand-calc recipe</u></b> (HW7 P2, k=2)
Points: P1(120,60) P2(140,70) P3(130,80) P4(170,40) P5(160,30) P6(180,20)
1. **Seeds by furthest heuristic**: first = (120,60). Distances from it: P2 22.36, P3 22.36, P4 53.85, P5 50, **P6 72.11** → 2nd center = **(180,20)**
2. **Assign**: table of point | d(c1) | d(c2) | cluster → {P1,P2,P3} → c1, {P4,P5,P6} → c2
3. **Update**: c1 = ((120+140+130)/3, (60+70+80)/3) = **(130,70)** · c2 = ((170+160+180)/3, (40+30+20)/3) = **(170,30)**
4. **Stop?** Centers moved, so do one more iteration. Nobody switches cluster → converged after iteration 2
5. **New point (140,60)**: d to (130,70) = 14.14, d to (170,30) = 42.43 → cluster 1

> [!tip] When k ≥ 3 with furthest heuristic
> For each point, take the distance to its **nearest** existing center. The next center is the point whose nearest-center distance is **largest**.

#### <b><u>Loss function</u></b>
- $\text{loss}=\sum_{\text{points}} \lVert x - \mu_{c(x)}\rVert^2$ = sum of **squared** distances to each point's own center (sklearn `inertia_`)
- each step can only lower (or keep) the loss → converges in finitely many steps
- the loss is **not convex** → many local minima → finds *a* minimum, not necessarily the best one

#### <b><u>Choosing seeds</u></b>
| Method | How | Issue |
|---|---|---|
| Random centers in the space | any random coordinates | can produce empty clusters (NB11 warning: "One of the clusters is empty") |
| Random data points | pick k actual points | two seeds in the same blob → bad split |
| **Furthest centers heuristic** | 1st random, each next = point farthest from all chosen centers | deterministic after the first pick; **picks outliers** |
| Many runs | rerun from different random starts, keep the lowest loss | `n_init=10` (R's `nstart`) |
| **k-means++** | 1st random, next chosen **randomly with probability ∝ distance** to the nearest center | still favors far points, but rarely outliers when #points ≫ #outliers; non-deterministic; theoretical guarantees; sklearn default |

#### <b><u>Strengths vs weaknesses</u></b>
| Strengths | Weaknesses |
|---|---|
| computationally efficient: **linear in # of points** | sensitive to initial centers |
| simple, fast, scalable | **k must be chosen beforehand** |
| seeding keeps improving (k-means++) | order of data points can matter |
| | converges, but not necessarily to the **global optimum** |
| | sensitive to outliers (the mean gets pulled), assumes round, similar-size clusters |

#### <b><u>Hard vs soft; flat vs hierarchical</u></b>
- **hard**: each point belongs to exactly 1 cluster (k-means) · **soft**: probabilistic membership in several (sneakers → sports apparel *and* shoes)
- **flat** (k-means): start with a partition and refine it · **hierarchical**: bottom-up *agglomerative* or top-down *divisive*
- **single-linkage agglomerative**: every point starts as its own cluster → merge the most similar pair → repeat until one cluster → **dendrogram**. Cluster-to-cluster distance can be the min (single), max (complete) or average

---

> [!question] Confusions & Questions
> - sklearn `KMeans(n_clusters=k, init='random', n_init=1)` matches the slides. Leaving `init` out uses k-means++.
> - `kmeans2(X, k)` returns a tuple `(centroids, labels)`: `[0]` = centers, `[1]` = which center each point belongs to.

### Action Items & Homework
- [ ] Redo HW7 P2 by hand; then try k=3 with the furthest heuristic on the same 6 points
