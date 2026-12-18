---
class: "[[CPSC 375 - Intro to Data Science & Big Data]]"
professor: "[[Dr. Kanika Sood]]"
topic: Final Exam Code Cookbook
date: 12/18/2026
tags:
  - lecture-notes
  - CPSC-375
  - Exam
created: 12/17/2026, 20:00
updated: 12/17/2026, 20:00
---
↑ [[CPSC 375 Final Exam Map]] · theory: [[375 Final - Distance Metrics]] · [[375 Final - k-Nearest Neighbors]] · [[375 Final - Evaluation Metrics]] · [[375 Final - k-Means Clustering]] · [[375 Final - Text Processing & TF-IDF]]

> [!summary] How to use
> Every cell below has been **run and checked** against slide/HW answers. Paste the setup cell first, then the cell that matches the question. Only change the parts marked `# <-- CHANGE`. The **checker** cells also verify your hand calculations.

---

### 0. Setup cell (paste first)
```python
import numpy as np, pandas as pd, math
from scipy.spatial import distance
from scipy.cluster.vq import kmeans2
from sklearn.model_selection import train_test_split, KFold
from sklearn.neighbors import KNeighborsClassifier, KNeighborsRegressor
from sklearn.preprocessing import MinMaxScaler
from sklearn.cluster import KMeans
from sklearn.metrics import (confusion_matrix, accuracy_score, zero_one_loss, precision_score,
                             recall_score, f1_score, ConfusionMatrixDisplay, classification_report)
from sklearn.feature_extraction.text import CountVectorizer, TfidfTransformer, TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity
from sklearn.datasets import load_iris
```

**Load a CSV in Colab** (HW6/HW7 style):
```python
# from google.colab import files
# uploaded = files.upload()                     # pick the file
# df = pd.read_csv("file.csv")                  # <-- CHANGE name
# df.head(); df.shape; df.columns; df["Class"].value_counts()
```
Cleaning patterns: `df = df[df["Glucose"] != 0]` (0 = missing, HW6) · `df = df.dropna()` · `df["y01"] = df["Class"].map({"B":0, "M":1})`

---

### 1. Distances
```python
a, b = [5, 0, -1], [7, 3, 5]                     # <-- CHANGE
print("euclid", distance.euclidean(a, b))         # 7.0
print("manhattan", distance.cityblock(a, b))      # 11
print("cosine sim", 1 - distance.cosine(a, b))    # scipy's cosine() is a DISTANCE

def jaccard_sim(s1, s2):
    s1, s2 = set(s1), set(s2)
    return len(s1 & s2) / len(s1 | s2)
print(jaccard_sim(['Apple','Tomatoes'], ['Apple','Tomatoes','Potatoes']))   # 0.667

def hamming(s, t):                                 # equal-length strings
    return sum(c1 != c2 for c1, c2 in zip(s, t))
print(hamming("shoe", "hose"))                     # 3
```

**Checker: 1-NN by hand on a small table** (HW6 P1). Prints every distance so you can copy the table:
```python
train = pd.DataFrame({'Preg':[2,3,2,1], 'BP':[74,58,58,54],          # <-- CHANGE table
                      'Class':['No','Yes','Yes','No']}, index=[1,2,3,4])
query = {'Preg':2, 'BP':70}                                           # <-- CHANGE query
feats = list(query)

def nn_table(train, query, feats):
    t = train.copy()
    q = pd.Series(query)
    t['euclid'] = np.sqrt(((t[feats] - q) ** 2).sum(axis=1))
    t['manhattan'] = (t[feats] - q).abs().sum(axis=1)
    return t

print(nn_table(train, query, feats))
# normalized version: min/max over train + query together (what HW6 did)
allrows = pd.concat([train[feats], pd.DataFrame([query])])
mn, mx = allrows.min(), allrows.max()
train_n = train.copy(); train_n[feats] = (train[feats] - mn) / (mx - mn)
query_n = ((pd.Series(query) - mn) / (mx - mn)).to_dict()
print(nn_table(train_n, query_n, feats))
```

**Checker: Jaccard 1-NN on sets** (slide 47 / HW7 P1):
```python
train_sets = {'A': ({'Apple','Banana','Soymilk','Yogurt'}, 'Vegetarian'),     # <-- CHANGE
              'B': ({'Apple','Peanuts','Yogurt'}, 'Vegetarian'),
              'C': ({'Tomatoes','Potatoes','Yogurt'}, 'Non-Vegetarian'),
              'D': ({'Apple','Tomatoes','Potatoes'}, 'Non-Vegetarian')}
q = {'Soymilk','Apple','Eggs'}                                               # <-- CHANGE
for name, (s, cls) in train_sets.items():
    print(name, f"{len(q & s)}/{len(q | s)} =", round(jaccard_sim(q, s), 3), cls)
# nearest = HIGHEST similarity
```

---

### 2. kNN
**Iris demo pattern (NB9):**
```python
iris = load_iris()
X, y = iris.data, iris.target
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3, random_state=42, shuffle=True)
knn = KNeighborsClassifier(n_neighbors=5)          # metric='manhattan' to switch
knn.fit(X_train, y_train)
y_pred = knn.predict(X_test)
print(accuracy_score(y_test, y_pred), knn.score(X_test, y_test))
print(confusion_matrix(y_test, y_pred))
```

**HW6 pattern: DataFrame, normalize, first-N split, error count:**
```python
# df = pd.read_csv(...)
df = pd.DataFrame(np.c_[iris.data, iris.target], columns=['f1','f2','f3','f4','Class'])  # stand-in; delete on exam
feats = ['f1', 'f2']                                  # <-- CHANGE feature columns
target = 'Class'                                      # <-- CHANGE label column

for c in feats:                                       # min-max normalize -> new ".Norm" columns
    df[c + '.Norm'] = (df[c] - df[c].min()) / (df[c].max() - df[c].min())
nfeats = [c + '.Norm' for c in feats]

df = df.sample(frac=1, random_state=0)                # stand-in only: iris is sorted by class; DON'T shuffle if told "first N rows"
train, test = df.iloc[:100], df.iloc[100:]            # <-- CHANGE N  (or train_test_split for random)

mod = KNeighborsClassifier(n_neighbors=1)
mod.fit(train[nfeats], train[target])
pred = mod.predict(test[nfeats])
errors = (pred != test[target]).sum()
print("errors:", errors, "of", len(test), "-> error rate", errors / len(test))
```

**Pick the best k (loop):**
```python
for k in [1, 3, 5, 7, 9, 11, 15, 21]:
    p = KNeighborsClassifier(n_neighbors=k).fit(train[nfeats], train[target]).predict(test[nfeats])
    print(k, (p != test[target]).sum())
# best k = the lowest error count (look for the elbow)
```

**kNN regression (NB10):**
```python
reg = KNeighborsRegressor(n_neighbors=3, metric='euclidean')
reg.fit([[1],[4],[6],[8],[9],[11]], [45,54,60,70,75,85])
print(reg.predict([[3],[4],[12]]))                    # [53, 53, 76.67] = mean of 3 nearest y's
```

**MinMaxScaler (NB10):** `scaled = MinMaxScaler(feature_range=(0,1)).fit_transform(df[feats])`

---

### 3. Evaluation metrics
**From labels:**
```python
y_true = ['M','M','B','B','M','B']                    # <-- CHANGE (y_test)
y_hat  = ['M','B','B','M','M','B']                    # <-- CHANGE (y_pred)
POS, NEG = 'M', 'B'                                   # <-- CHANGE which class is positive

cm = confusion_matrix(y_true, y_hat, labels=[NEG, POS])   # forces [[TN,FP],[FN,TP]]
TN, FP, FN, TP = cm.ravel()
print(cm); print(dict(TP=TP, FP=FP, FN=FN, TN=TN))
print("accuracy ", accuracy_score(y_true, y_hat))
print("error    ", zero_one_loss(y_true, y_hat))
print("precision", precision_score(y_true, y_hat, pos_label=POS))
print("recall   ", recall_score(y_true, y_hat, pos_label=POS))
print("f1       ", f1_score(y_true, y_hat, pos_label=POS))
print(pd.crosstab(pd.Series(y_true, name='Actual'), pd.Series(y_hat, name='Predicted')))
# ConfusionMatrixDisplay.from_predictions(y_true, y_hat)       # picture version
# print(classification_report(y_true, y_hat))                   # everything at once
```

**Checker: from counts** (when the question gives a table):
```python
def metrics(TP, FP, FN, TN):
    n = TP + FP + FN + TN
    P = TP / (TP + FP) if TP + FP else float('nan')
    R = TP / (TP + FN) if TP + FN else float('nan')
    F = 2 * P * R / (P + R) if P + R else float('nan')
    return dict(accuracy=(TP+TN)/n, error=(FP+FN)/n, precision=P, recall=R,
                specificity=TN/(TN+FP) if TN + FP else float('nan'), f1=F)

print(metrics(TP=219, FP=7, FN=20, TN=437))     # HW7 k-means: acc .960 P .969 R .916 F .942
print(metrics(TP=239, FP=444, FN=0, TN=0))      # HW7 silly: acc .350 R 1.0 F .518
print(metrics(TP=90, FP=140, FN=210, TN=9560))  # slide 14: P .391 R .30 acc .965
```

**K-fold CV (NB12):**
```python
df = pd.DataFrame({'Credit score':[600,650,800,550,660,750],
                   'Income':[50000,60000,55000,55000,50000,59000],
                   'Risk':['High','Low','High','Low','Low','High']}, index=range(1,7))
X, y = df[['Credit score','Income']], df['Risk']
accs = []
for tr, te in KFold(n_splits=3, shuffle=True, random_state=1).split(X):    # <-- CHANGE k
    m = KNeighborsClassifier(n_neighbors=1).fit(X.iloc[tr], y.iloc[tr])     # .iloc because tr/te are positions
    accs.append(accuracy_score(y.iloc[te], m.predict(X.iloc[te])))
print(accs, "mean", np.mean(accs))
```

---

### 4. k-means
**Checker: hand-calc** (furthest seeds + one iteration at a time, HW7 P2):
```python
pts = np.array([[120,60],[140,70],[130,80],[170,40],[160,30],[180,20]], float)   # <-- CHANGE
k = 2                                                                            # <-- CHANGE

def furthest_centers(X, k, first=0):
    centers = [X[first]]
    for _ in range(1, k):
        d = np.min([np.linalg.norm(X - c, axis=1) for c in centers], axis=0)  # dist to NEAREST chosen center
        centers.append(X[np.argmax(d)])                                       # take the point FARTHEST from that
    return np.array(centers)

def kmeans_step(X, C):
    D = np.linalg.norm(X[:, None, :] - C[None, :, :], axis=2)    # rows = points, cols = centers
    labels = D.argmin(axis=1)
    newC = np.array([X[labels == j].mean(axis=0) for j in range(len(C))])
    print(pd.DataFrame(D.round(2), columns=[f"d(c{j+1})" for j in range(len(C))]).assign(cluster=labels + 1))
    print("new centers:\n", newC)
    return labels, newC

C = furthest_centers(pts, k)          # or C = np.array([[..],[..]]) if the question gives the seeds
print("seeds:\n", C)
for it in range(1, 10):
    print(f"--- iteration {it}")
    labels, newC = kmeans_step(pts, C)
    if np.allclose(newC, C):
        print("centers unchanged -> STOP"); break
    C = newC
print("loss (sum sq dist):", ((pts - C[labels]) ** 2).sum())
new_pt = np.array([140, 60])                                    # <-- CHANGE: which cluster?
print("new point -> cluster", np.linalg.norm(C - new_pt, axis=1).argmin() + 1)
```

**sklearn (slide 38 / NB11 / HW7 P3):**
```python
iris = load_iris()
petal = iris.data[:, 2:4]                                   # or df[["ClumpThickness","CellSize","Nuclei"]]
km = KMeans(n_clusters=3, init='random', n_init=10, random_state=0)   # n_init = R's nstart
km.fit(petal)
print(km.cluster_centers_)     # centers
print(km.labels_)              # cluster of each row
print(km.inertia_)             # k-means loss
print(confusion_matrix(iris.target, km.labels_))   # rows = true class, cols = cluster id (ids are arbitrary!)
# HW7: confusion_matrix(df["Class"].map({"B":0,"M":1}), km.labels_)
```

**scipy (slide 37 / NB11):**
```python
centroids, labels = kmeans2(petal, k=3, seed=1)       # [0] = centers, [1] = labels
print(centroids)
```

**Plot points + centers (NB11, plotnine):**
```python
# from plotnine import *
# df_p = pd.DataFrame(petal, columns=['pl','pw']); df_p['cluster'] = km.labels_.astype(str)
# df_c = pd.DataFrame(km.cluster_centers_, columns=['pl','pw'])
# (ggplot() + geom_point(df_p, aes('pl','pw', color='cluster'))
#   + geom_point(df_c, aes('pl','pw'), color='red', size=5, shape='D'))
```

**Elbow (choosing k):**
```python
for kk in range(1, 8):
    print(kk, round(KMeans(n_clusters=kk, n_init=10, random_state=0).fit(petal).inertia_, 2))
```

---

### 5. Text
**Term-document matrix + tf-idf (slides 18–19):**
```python
docs = pd.Series(["The cat sat on the mat.",                     # <-- CHANGE (or df["text"])
                  "The dog sat on the log!",
                  "Cats and dogs washing, washed, wash."])
vectorizer = CountVectorizer()                    # lowercase=True by default; add stop_words='english'
X_count = vectorizer.fit_transform(docs)
tdm = pd.DataFrame(X_count.toarray(), columns=vectorizer.get_feature_names_out())
print(tdm)                                        # rows = docs, cols = terms (counts)

transformer = TfidfTransformer()
X_tfidf = transformer.fit_transform(X_count)
tfidf = pd.DataFrame(X_tfidf.toarray(), columns=vectorizer.get_feature_names_out())
print(tfidf.round(3))
# one-step equivalent: TfidfVectorizer().fit_transform(docs)
print(pd.DataFrame(cosine_similarity(X_tfidf), index=range(len(docs)), columns=range(len(docs))).round(3))
```

**Checker: manual tf-idf the slide way** (tf = count/doc length, idf = ln(N/df)):
```python
N = len(tdm)
tf = tdm.div(tdm.sum(axis=1), axis=0)
df_t = (tdm > 0).sum()                    # number of docs containing each term
idf = np.log(N / df_t)                    # np.log10 if the question uses log base 10
print(pd.DataFrame({'df': df_t, 'idf': idf.round(3)}))
print((tf * idf).round(3))
```

**Preprocessing: lowercase, stop words, stemming:**
```python
from nltk.stem import PorterStemmer
from sklearn.feature_extraction.text import ENGLISH_STOP_WORDS
ps = PorterStemmer()
print([ps.stem(w) for w in ["wash", "washed", "washing"]])     # ['wash','wash','wash']

def clean(text):
    words = text.lower().split()                                       # lowercase + tokenize
    words = [w.strip('.,!?;:"\'()') for w in words]                    # drop punctuation
    words = [w for w in words if w and w not in ENGLISH_STOP_WORDS]    # stop words
    return ' '.join(ps.stem(w) for w in words)                         # stemming
cleaned = docs.apply(clean)
print(cleaned)
vec2 = CountVectorizer()
print(pd.DataFrame(vec2.fit_transform(cleaned).toarray(), columns=vec2.get_feature_names_out()))
```

**Word frequencies + word cloud:**
```python
freqs = tdm.sum().sort_values(ascending=False)       # what a word cloud draws
print(freqs.head(10))
# from wordcloud import WordCloud                    # preinstalled in Colab
# import matplotlib.pyplot as plt
# wc = WordCloud(background_color='white', stopwords=ENGLISH_STOP_WORDS).generate(' '.join(docs))
# plt.imshow(wc); plt.axis('off'); plt.show()
```

**Cosine by hand-check (slide 32):**
```python
counts = pd.DataFrame({'SaS':[115,10,2,0], 'PaP':[58,7,0,0], 'WH':[20,11,6,38]},
                      index=['affection','jealous','gossip','wuthering'])
print(pd.DataFrame(cosine_similarity(counts.T), index=counts.columns, columns=counts.columns).round(3))
```

---

> [!question] Confusions & Questions
> - `KeyError` → print `df.columns`, since names are case/space sensitive. `ValueError: pos_label` → set `pos_label=` to a label that actually exists.
