---
class: "[[CPSCP 488 - Natural Language Processing]]"
professor: "[[Dr. Christopher Ryu]]"
topic:
date: 12/10/2026
tags:
  - lecture-notes
created: 12/10/2026, 17:55
updated: 12/10/2026, 17:55
---

> [!summary] Lecture Summary
> *(Write a 1-2 sentence summary of this lecture after class)*

###  Materials
*(Drag and drop your PDF slides or syllabus below this line)*
- 


---

###  Notes
*explain each topic group in your own words: what it is, why it exists, its trade-off, an example*
### <b><u>Purpose of Large Scale Pretraining</u></b>
- what it is: training a neural network to perform language modeling on a large data set
- why it exists: allows the models to generalize better, initializes parameters, saves the networks parameters
- trade-off: it is very costly
- example: T5 is an example of pre-training that does many NLP tasks as text-to-text (summarization, translation)
### <b><u>Pretraining Objectives</u></b>
- what it is: the objectives are Masked Language Model (MLM), Causal Language Model (CLM) and Next Sentence Prediction (NSP)
- why it exists: 
	- MLM - predicts the randomly masked tokens in a sequence to understand bidirectional context
	- CLM - predicts the next token in a sequence to understand unidirectional context
	- NSP - determines whether one sentence follows another to understand the relationships between the sentences (bidirectional context)
- trade-off: 
	- MLM - poor at open generation
	- CLM - can't see future tokens when encoding a word
	- NSP - adds overhead
- example: 
	- MLM - BERT is an example of MLM that understands the text. it performs sentiment analysis
	- CLM - ChatGPT is an example of CLM that generates tokens and cannot see future tokens
	- NSP - an example of NSP would be BERT's other pre-trained task of 



---

> [!question] Confusions & Questions
> - 

### Action Items & Homework
- [ ] 