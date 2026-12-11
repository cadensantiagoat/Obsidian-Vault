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
### <b><u>Pretraining Objectives/MLM vs CLM vs NSP</u></b>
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
### <b><u>Word Embeddings vs LM Pretraining</u></b>
- what it is: word embeddings captures the meanings of words but is static. LMs pre-training takes word embeddings as input and have dynamic contextual embeddings
- why it exists: word embeddings remain static. pre-training allows for more complex modeling objectives.
- trade-off: word embeddings remain static. pre-training is costly. 
- example: word embeddings is word2vec and pre-training would be BERT's NSP task. 
### <b><u>Encoder / Decoder/ Enc-Dec</u></b>
- what it is: 
	- Encoder only: understands bidirectional context
	- Decoder: understands unidirectional context 
	- Enc-Dec: encoder understand bidirectional context and decoder trains the model through language modeling
- why it exists:
	- Encoder only: understands the context of the sequence 
	- Decoder: for language modeling to generate text
	- Enc-Dec: was found to be better than just decoder
- trade-off: 
	- Encoder: bad at open generation
	- Decoder: can't see future tokens
	- End-Dec: has higher complexity and training overhead and also splits total parameter budget in half
### <b><u>CLS Token in BERT</u></b>





---

> [!question] Confusions & Questions
> - 

### Action Items & Homework
- [ ] 