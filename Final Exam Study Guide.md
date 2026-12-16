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
- what it is: training a pretrained model to follow human-written instructions. it adjusts model parameters to improve following instructions
- why it exists: train to answer questions, summarize, classify and perform general-purpose or domain specific tasks. teaches model to learn language
- trade-off: expensive to collect ground-truth data for tasks and there are knowledge limitations. 
### <b><u>RLFH (reinforcement learning from human feedback)</u></b>
- training a model with reinforcement learning but with a model of human preferences. we use a reward model that is trained on a dataset of human comparisons
- why it exists: to train our LM to maximize expected reward based off of human preferences
- trade-off: human in the loop is expensive and human judgements are noisy or mis-calibrated
### <b><u>Pros/Cons of fine-tuning</u></b>
- pros: 
	- more efficient computation for tuned tasks
	- can make models more suited for specified objectives
- cons: 
	- expensive and resource intensive
	- model may overwrite general knowledge learned during training
	- overfitting/bias
	- model's knowledge can freeze after tuning
### <b><u>RAG</u></b>
- what it is: technique that combines retrieval and generation models to enhance LLM capabilities. It retrieves relevant information and then generates output that takes into account the model's own internal knowledge and incorporates relevant information from retrieved documents
- why it exists: it doesn't suffer from the problems of finetuning. Uses less resources and more efficient. it deals with knowledge limitation and improves accuracy
- trade-off: 
### <b><u>How LLMs understand questions</u></b>
1. tokenize user's question
2. neural network processing
	- identify the semantic relationships
	- construct internal representation that captures the info to answer question
3. contextual reasoning and computation
4. probability distribution over next tokens
5. token generation 
6. final response
### <b><u>Hallucination Causes and Fixes</u></b>
- what it is: LLMs generate next word based  on likelihood and not based on fact-checking
- LLMs don't know facts and instead encode patterns of text
- to reduce:
	- fine-tune with factually correct data
	- RAG
	- post-generation fact checking
## Day 3
### <b><u>Intelligent Agents vs Traditional AI</u></b>
- what is is: agents are anything that can perceive its environment through sensors and acting upon the environment through actuators
- why it exists: User's problems can be solved autonomously with little human intervention
- trade-off: 
	- traditional agents: rule based and used mainly for task automation and can't handle uncertainty
	- expensive and difficult to develop
### <b><u>LLMs as agent foundation, building agents</u></b>
- what it is: using LLM models as the primary engine of an agent
- why it exists: LLMs have natural language understanding meaning that they can have context-aware planning and they have both general and domain specific knowledge
- trade-off: LLM only not sufficient since there are no persistent goals, memory, or actions
### <b><u>Autonomy & Alignment</u></b>
- what it is: it's when the agent can perceive, plan, reason, execute, and learn for a specific goal without human intervention
- why it exists: to create end-to-end autonomous workflows that enable the agent lifecycle
- trade-off: 
### <b><u>Cognitive Loop</u></b>
- what it is: 
	- Percept: collect inputs from the environment
	- Think/Reason: interpret data and select action
	- Act: execute action in environment
	- Learn/Adapt: improve performance based on feedback
- why it exists: it exists as the agent's decision making answers "what should i do"
### <b><u>Agentic AI Systems</u></b>
- what it is: systems based on intelligent agents
- why it exists: this is because complex tasks and workflows require all possible AI capabilities so we combine them so that they are autonomous end-to-end
### <b><u>Agentic vs Traditional Workflows</u></b>
- what it is: 
	- traditional: rigid and rule base with no room for adaptation. 
	- agentic: can adapt and leverage autonomous agents to perceive, reason, learn, and execute. it is dynamic and iterative
- why it exists: it exists to be able to adapt to real time business needs and to be able to achieve the desired outcome despite unexpected situations
### <b><u>Multi-agent systems</u></b>
- what it is: different agents using different reasoning methods
- why it exists: enables distributed intelligence to achieve individual or group goals
- trade-off: complex interactions and predicting behaviors is difficult
### <b><u>Frameworks</u></b>
- what it is: used to create agents/LLMs and to provide the basic structure and modules
	- LangChain/LangGraph: standardizes building LLM powered applications and allows LLM to connect to other components
	- CrewAI: agents are structured like human teams
	- ADK: multi language and multimodal support
	- Claude SDK: managed query() loop with prebuilt and custom tools and has subagents and sessions
- why it exists: it increases the speed of developing built-in tools and has easier error handling and integration/production deployment
- trade-off: less control and framework abstractions can hide what's actually happening
### <b><u>Reasoning Patterns</u></b>
- CoT: a single pass reason for general problem solving
- ReAct: reason + act(tool use) used for dynamic, uncertain environments
- ReWOO: plan first, then execute used for predictable, structured workflows
- Tree-of-Thought: Branch exploration used for search and optimization
- Graph-of-Thought: interconnected reasoning for complex designs and synthesis
- Algorithm-of-Thought: follows an explicit algorithm used for problems with known procedures
### <b><u>QA Systems & Info Sources</u></b>
- what it is: answers the questions posed by humans in natural language
- why it exists: lots of practical applications since people ask a lot of questions
- trade-off: various information sources, various questions and answer types and it is difficult to come up with answers with the flexibility and ambiguity of human language. 
### <b><u>QA Pipeline, Question Understanding, Answer generation</u></b>
- what it is: 
	1. Understand Questions
	2. Locate and extract relevant information
	3. Generate answers
- why it exists: 
	- understand what is being asked, what type of answer is expected, and the constraints
	- Closed-domain QA/Open-domain QA
	- select from multiple options and produce an answer
### <b><u>Semantic search vs IR; IR vs IE</u></b>
- what it is: 
	- Information Retrieval: keyword based document search in a search engine
	- semantic search: combines keyword and semantic distance calculation
	- Information Extraction: extract meaningful and structured information from unstructured or semi-structured data
### <b><u>QA approaches, Traditional NLP tasks, LLM-based QA</u></b>
- methods and techniques
	- rule-based matching
	- traditional ML
	- embedded-based semantic similarity
	- Transformer models
	- LLMs
- traditional NLP tasks
	- understand the questions
	- IR/IE
	- reading comprehension
	- natural language generation
- LLM based 
## Day 4
### <b><u>Neural RC, Attention (Attentive Reader, BiDAF)</u></b>
- what it is: the modern methods of reading comprehension. This uses RC by classification, RNN-based, attention mechanism, transformer based models, and RAG. 
	- Attentive reader: Uses BiLSTM to capture contextual embedding for each token. Uses cross-attention and trains to generate a probability distribution to identify the start and end positions of the answer span in a passage. Output uses a softmax classifier for multiple choice questions
	- Bidirectional Attention Flow (BiDAF): Output of encoding is an embedding vector for each token in the passage and question. the attention layer is passage-to-question and question-to-passage attention combined. The output computes probability distribution over the passage to predict the start and end of the text span that answers the query
- why it exists: many NLP tasks can be reduced to a reading comprehension problem that requires IE
- trade-off: 
	- Attentive reader: unable to handle multi-hop reasoning and long passages
	- BiDAF: 
### <b><u>Benchmarks (SQuAD)</b></u>
- what it is: a QA dataset for RC that has 3 gold answers for each answer. The two metrics are an Exact match or through F1
- why it exists: to evaluate how well a model is at RC
- trade-off: SQuAD is "almost solved" today. 
### <b><u>Transformers vs LSTM</u></b>
- what is is: BERT is the transformer used for RC.
- why it exists: pretraining is a game changer that performs really well in SQuAD metrics. 
### <b><u>Why RC isn't solved</u></b>
- what it is: RC isn't solved due to hallucinations and a lack of guarantee to be up to date with facts. There are also ambiguity and reasoning challenges. 
- why it exists: Current systems perform poorly on out of domain questions or trick questions. Systems trained on one data sent can't generalize to other datasets
### <b><u>Open-domain QA (DrQA), KB-QA</u></b>
- what it is: a much more challenging but more practical problem. 
	- DrQA: takes a large collection of documents and produces an answer in an attempt to scale up RC in open-domain QA
	- Knowledgebase QA: uses Resource Description Framework which is a fundamental data structure used in knowledge bases for semantic Web and ontologies. 
### <b><u>Dialogue vs QA, components, challenges</u></b>
- what is is: Dialogue is multi-turn, context-sensitive, task-oriented, and/or open-domain. The core components are user input processing, dialogue management, NLU, backend integration and knowledgebase, natural language generation, and the user feedback loop
- why it exists: to have systems designed to interact with users through natural language
- trade-off: Difficult to implement due to linguistic dynamics, knowledge and information being limited, and to system engineering being challenging
### <b><u>Linguistic dynamics, turns, speech acts, grounding</u></b>
- what it is: The way humans have conversations. There is a turn structure as if it were a game where each player takes turns. 
	- Speech acts: function of an utterance or what the speaker is doing by saying something. 
		- Constative: answering, claiming, confirming, denying, disagreeing, stating
		- Directive: advising, asking, forbidding, inviting, ordering, requesting
		- Commissives: promising, planning, vowing, betting, opposing
		- Acknowledgements: apologizing, greeting, thanking 
	- Grounding: acknowledging the listener has understood the speaker
### <b><u>Design methods: rule/frame/corpus/LLM</u></b>
- what it is / why it exists / trade off:
	- rule-based: hand crafted rules / cheap and safe / not flexible
	- frame-based: structured representation using frames and slots / useful for task-oriented dialogues
	- corpus-based: uses ML and IR to learn from interaction datasets / cheap in terms of engineering / expensive in terms of data and computation
	- LLM: reasoning, NLU, Agentic AI
### <b><u>Frames, slots, GUS</u></b>
- what it is: 
	- Frames: data structure that represents a stereotyped situation for knowledge representation
	- Slots: the variable, properties, or components that define the frame
	- Genial Understanding System: a frame-based system that contains one or more frames. 
- why it exists: 
	- Frames: to represent the overall knowledge structure
	- Slots: to have values and defaults that define frames
	- GUS: designed to help a user complete a task
### <b><u>Corpus-based, Seq2Seq</u></b>
- what it is: shift from hard-coded rule-based method to data-driven method using ML and IR. Seq2Seq is end-to-end dialogue generation by transforming a user dialogue turn into a response by the RNN/LSTM neural system
- why it exists: Precursor to modern neural ranking and RAG
- trade-off: 
	- Seq2Seq: lack of diversity, consistency, knowledge, empathy
### <b><u>Empathy</u></b>
- why it exists: models without empathy might give the user a bad experience
### <b><u>LLM limits/LLMs in TOD</u></b>
- what it is: LLM is non-deterministic. It struggles with multi-turn retention, state and goal updates and hallucinates. 
### <b><u>Task-oriented DS, DST, policy</u></b>
- what it is: Dialogue acts (speech acts + grounding), slot filling w/ ML, Automatic Speech Recognition, Dialog State Tracker (maps partial dialogues into dialogue states), dialog policy, Natural Language Generation and Text to Speech
### <b><u>Evaluation</u></b>
- Chatbots: Human evaluation / time consuming
- Task-based Dialogue systems: slot error rate for a sentence, end-to-end evaluation, efficiency cost, quality cost
## Day 5
### <b><u>Ontology in Philosophy vs computing</u></b>
- what it is:
	- philosophy: study of being, classification of being, existence, reality
	- computing: a formal specification of a shared conceptualization within a specific domain
- why it exists:
	- philosophy: used to be the study of fundamental and intellectual questions
	- computing: so that systems can understand and reason about them
### <b><u>Why ontologies; applications</u></b>
- what it is: can be a shared semantic foundation. it also has knowledge reuse and a shared understanding
- why it exists: it provides common vocabulary and constraints that hold across the applications
### <b><u>Semantic Web Stack</u></b>
- Resource Description Framework (RDF) stores data
- Web Ontology Language (OWL) defines meaning, reasoner infers facts
- SPARQL queries results
### <b><u>Ontologies -> KBs, DB vs KB, standards</u></b>
- what it is: Knowledge bases are a structured repository of facts and relationships 
- why it exists: for NLP to query it in order to understand language
### <b><u>RDF triples, components, serializations, datasets</u></b>
- what it is: 
	- Resource Description Frameworks: represent, interlink, and share structured data across the web. RDF triples cover (subject, predicate, object)
	- RDF datasets: a collection of RDF graphs that contain information from multiple sources
	- Serializations:
		- Turtle: human readable, concise syntax
		- JSON-LD: standard JSON extended 
		- RDF/XML: original XML-based syntax
		- N-Triples: line-separated statements ideal for large-scale data ingestion
- why it exists: it structures information as a directed graph of interconnected statements
### <b><u>RDFS</u></b>
- what it is: RDF Schema which is a semantic extension of RDF that provides arbitrary graph facts and allows defining classes, subclasses, and property relationships
- why it exists: it not only stores data but describes the relationships between entities. it also allows inference systems to deduce new facts logically due to semantic expressiveness. 
### <b><u>DL vs FOL, components, DL family (ALC, SHOIN...)</u></b>
- what it is:
	- First-Order Predicate Logic (FOL): quantifiers apply strictly to individual objects, not to predicates or sets. it consists of constants, variables, functions, predicates that return T/F, and quantifiers
	- Description Logics (DL): a family of formal knowledge representation languages that provide a logical foundation for representing and reasoning about knowledge. It's components are concepts, individuals, roles, and assertions and axioms
- why it exists: 
	- FOL: high expressive power
	- DL: Decidable
- trade-off:
	- FOL: semi-decidability and undecidability
	- DL: more restricted since it does not allow arbitrary FOL-style combination sof variable and predicates
### <b><u>Open vs closed world</u></b>
- what it is:
	- Open-world assumption (OWA): if a statement is not entailed by the knowledge base then it isn't necessarily false but could be unknown
	- Closed-world Assumption (CWA): if a statement can't be derived from the KB than it is assumed to be false
### <b><u>DL reasoning tasks; Tableau</u></b>
- concept satisfiability: can a concept have any instances?
- subsumption does every C belong o D?
- instance checking: is individual *a* an instance of C
- KB consistency: is there at least one model of the KB?
### Day 5
### <b><u>OWL pupose, principles/profiles, reasoning, pros/cons</u></b>
- what it is: Web Ontology Language (OWL) is for representing rich domain knowledge with formally defined semantics
- principles: 
	- Open World Assumption (OWA)
	- Non-unique names (NUNA)
		- different URIs/names does not imply distinct entities unless explicitly stated
	- Automated inference
- reasoning: "a PetOwner is a Person who owns at least one Animal"
- pros: 
	- constructs ontologies describing the domains
	- knowledge representation with semantics and logical inference
		- describes concepts
		- gives meaning
		- derives new facts via inference
- cons:
	- limitations in expressivity
	- syntax problems
	- problems with the semantics
### <b><u>SPARQL</u></b>
- what it is: the standard W3C query language for RDF graphs that is similar to SQL but for RDF graph
- why it exists: to be able to get the knowledge that you want to retrieve
### <b><u>Building ontologies vs KBs</u></b>
- what is is: 
	- Ontology: building a Terminological Box (Tbox); classes, properties, constraints, axioms and adding an Assertion box (Abox); instances, facts, data nodes, inference to the Tbox
	- Knowledge Base: 
		- data extraction and mapping
		- entity resolution and linking
		- validation with SHACL
		- load into a triplestore
		- reasoning and querying
### <b><u>Knowledge graphs</u></b>
- what it is: the graph topology of synthesizing the concepts of semantic networks, frames, classes
- why it exists: it has enterprise scale implementation that combines semantic models with actual instance data and enforces strict mathematical Description Logic (DL) and global identifiers (URIs)
### <b><u>Neo4j vs OWL/SPARQL</u></b>
- what it is: graph database that uses labeled property graphs. no DL/OWL so you need to integrate it
- why it exists: fast retrieval due to no native DL/OWL reasoning
### <b><u>Why KBs with LLMs; integration</u></b>
- what it is: We use KBs with LLMs since knowledgebases can be updated without retraining the model. The model in parametric memory freezes after training. we can also have private and proprietary business data and knowledge without the LLM having all domain knowledge. 
### <b><u>GraphRAG vs RAG; pipeline</u></b>
- what it is: 
	- RAG: vector database from documents
		- User natural language query
		- LLM interprets questions and determines database query
		- Midleware/agent/application validates query
		- DBMS returns query results to LLM for interpretation and explanation
		- user receives an answer
	- GraphRAG: replaces or augments vector search by structuring unstructured text into a knowledge graph.
		1. Offline indexing (graph construction)
		2. Online query modalities (retrieval and generation)
			- local search
			- global search
- why it exists: 
	- GraphRAG: it bridges the gap between LLMs and Knowledge Graphs
- trade-off: high indexing cost and high overhead for simple queries

> [!question] Confusions & Questions
> - 

### Action Items & Homework
- [ ] 