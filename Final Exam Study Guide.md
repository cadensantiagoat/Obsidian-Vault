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
## Day 1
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
- example:
	- 
### <b><u>CLS Token in BERT</u></b>
- what it is: CLS is a special token placed at the beginning of the chunk to predict whether one chunk follows another or not
- why it exists: it exists to do NSP pre-training to understand the bidirectional context of the chunk
- trade off: it can't generate text due to bi-directionality
### <b><u>T5 prefixes vs GPT Prompting</u></b>
- what it is:
	- T5 Prefix: a specific token added to an input to increase a model's understanding during training or inference. this affects the model's parameters
	- GPT in-context learning: similar to T5 Prefix where it learns through examples but it occurs during inference. this does not affect the model's parameters
- why it exists: 
	- T5 Prefix: increases a model's understanding
	- GPT in-context learning: increases the model's understanding by seeing the example and uses it's pre-existing knowledge to generate a more accurate answer at inference time
- trade-off: 
	- T5 Prefix: trades flexibility for parameter efficiency
	- GPT ICL: higher compute but is more adaptable
## Day 2
### <b><u>Full Finetuning vs Parameter Efficient Tuning</u></b>
- what it is: 
	- Full FT: fine tune every parameter in a pretrained model
	- PEFT: lightweight finetuning method that adapts pretrained models in a constrained way
- why it exists: 
	- Full FT: works well
	- PEFT reduces cost and time and has less overfitting and more efficient inference
- trade-off: 
	- Full FT: memory intensive, expensive, takes a lot of time
	- PEFT: tasks can be underfit
### <b><u>Adapters, prefix-tuning, Low-Rank Adaptation (LoRA), BitFit (Bias-Term Fine-Tuning), IA^3</u></b>
- what it is:
	- Adapter tuning: adding small layers into the transformer block called adapters and they are the only layers trained with new data
	- prefix-tuning: virtual vectors in the input or attention layers to the model that are invisible and tunes the model without changing the weights
	- LoRA: update the lower rank matrices instead of the full weight matrices
	- BitFit: fine-tunes only the bias terms
	- IA^3: learns a small learning scaling factor and applies it to attention and feed-forward outputs
- why it exists:
	- Adapter tuning: modular and efficient
	- prefix-tuning: lightweight and good at text generation tasks
	- LoRA: good trade off of performance and efficiency and is easier than prefix-tuning
	- BitFit: extremely simple and surprisingly effective
	- IA^3: simple to implement since no new matrices or added tokens are needed
- trade-off:
	- prefix-tuning: can tune only 0.1% of parameters
	- LoRA: may not be enough for complex tasks and you have to choose what the low ranks are
	- BitFit: less flexible for complex tasks and works best with a well pretrained model
	- IA^3: not very effective for complex tasks
### <b><u>Instruction Fine-tuning</u></b>



---

> [!question] Confusions & Questions
> - 

### Action Items & Homework
- [ ] 