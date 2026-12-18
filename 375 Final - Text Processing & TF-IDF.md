---
class: "[[CPSC 375 - Intro to Data Science & Big Data]]"
professor: "[[Dr. Kanika Sood]]"
topic: Text Processing & TF-IDF
date: 12/09/2026
tags:
  - lecture-notes
  - CPSC-375
  - Exam
created: 12/17/2026, 20:00
updated: 12/17/2026, 20:00
---
↑ [[CPSC 375 Final Exam Map]] · similarity via [[375 Final - Distance Metrics#Cosine similarity]] · code [[375 Final - Code Cookbook#5. Text]] · related: [[Text Processing Classification]] (CPSC 488, same ideas)

> [!summary] Lecture Summary
> To classify or cluster documents, turn each one into a vector: **bag of words** (word order ignored), one dimension per term. Raw counts → tf-idf weights, so words that are rare across documents count more. Compare documents with **cosine similarity**, not Euclidean distance.

###  Materials
- [[CPSC375_W14_L13_TextAnalysis-Classification.pdf|Text deck p3–33]] (slides courtesy Dr. Panangadan) · ⚠️ no class demo notebook was posted, so use the Cookbook

---

###  Notes
#### <b><u>Document categorization</u></b>
- given documents labeled with categories → build a model that assigns categories to new, unlabeled documents (supervised)
- vector space → you can also **cluster** documents (unsupervised)

#### <b><u>Vector space / Bag-of-words model</u></b>
- each **term = a dimension (axis)**, each **document = a vector (point)**
- **ignores word order**: "John is quicker than Mary" and "Mary is quicker than John" get the **same** vector
- very **high-dimensional** (tens of thousands of terms) but **sparse** (mostly zeros)

#### <b><u>Term-document matrix</u></b>
- **binary incidence**: 1 if the term appears in the doc, else 0
- **count matrix**: number of times term t appears in doc d
- **weight matrix**: tf-idf values (real numbers)
- sklearn `CountVectorizer` gives **rows = documents, columns = terms** (a document-term matrix, i.e. the transposed version)

#### <b><u>Term frequency (tf)</u></b>
- how often t appears in d. Slide 33 version: $tf = \dfrac{\text{count}(t,d)}{\text{total terms in } d}$ (SaS: affection 115/127 = 0.905)
- (some textbooks use the raw count, or 1+log(count))

#### <b><u>Document frequency and idf</u></b>
- $df_t$ = **number of documents containing t**. Rare words are more informative ("arachnocentric" > "the")
- $idf_t = \log(N/df_t)$, one value per term in the corpus
- slide 13 with N = 1,000,000, **natural log**:

| term | df | idf = ln(N/df) |
|---|---|---|
| calpurnia | 1 | 13.8 |
| animal | 100 | 9.2 |
| sunday | 1,000 | 6.9 |
| fly | 10,000 | **4.6** |
| under | 100,000 | **2.3** |
| the | 1,000,000 | 0 |
- a word that appears in **every** doc gets idf = 0, so it's useless for telling docs apart
- (log10 version: 6, 4, 3, 2, 1, 0)

#### <b><u>tf-idf</u></b>
- $w_{t,d} = tf_{t,d} \times idf_t$. High when a term is **frequent in this doc** but **rare in the collection**
- each doc becomes a real-valued vector of tf-idf weights (binary → count → weight)
- ⚠️ sklearn's `TfidfTransformer` uses **smoothed** idf = ln((1+N)/(1+df)) + 1 and then L2-normalizes each row, so its numbers won't match a hand calc. That's expected. Say so if asked

#### <b><u>Preprocessing</u></b> (reduces the number of dimensions)
| Step | What | Example |
|---|---|---|
| tokenization | split text into words | "The cat sat." → the, cat, sat |
| **lowercase** | merge case variants | Run, run → run |
| **stop words** | drop very common words with little meaning | a, an, the, of |
| **stemming** | chop words to their root | wash, washed, washing → wash |
- why: English has ~170k words (~1M with senses) while an adult uses ~20k, so cut the vocabulary to cut dimensions and noise
- **text pipeline** (slide 24): tokenize → remove stop words → stem → count words → word cloud → tf-idf vectors → categorize

#### <b><u>Word clouds</u></b>
- a picture of word frequencies: **bigger font = more frequent**. Quick EDA of what a corpus is about
- remove stop words first, or "the/and/of" dominate the cloud
- code: `WordCloud().generate(text)` or `.generate_from_frequencies(dict)` (see the Cookbook)

#### <b><u>Cosine similarity for documents</u></b>
- Euclidean distance is a **bad idea**: it's large for vectors of different **lengths**, even when the word distribution is the same
- use the **angle**: rank docs by increasing angle = decreasing cosine
- full worked example → [[375 Final - Distance Metrics#Cosine similarity]] (SaS ≈ PaP 0.999, both ≈ 0.47 with WH)

---

> [!question] Confusions & Questions
> - Lowercasing/stop words/stemming lose information (e.g. "US" vs "us"), which is the trade-off for fewer dimensions.

### Action Items & Homework
- [ ] Compute tf-idf by hand for 3 tiny docs, then check with the Cookbook manual cell
