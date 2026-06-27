---
status: In Progress
tags:
  - MATT/more-than-words
source:
date: 2026-04-07T21:58:00
updated: 2026-04-09T17:30:00
aliases:
contexts: Career
---


**Questions**
1. How good is an LLM at labelling unstructured data that resembles a persons opinion? 
	Can it correctly label the sentiment of a ND persons thought?
2. A list of all techniques that is used to extract data.
	1. Regex pattern matching 
	2. Tokenization & lemmatization
		Byte Pair Encoding 
		WordPiece
		lemmatization is mapping a word to its root meaning (better -> Good)
	3. Sentiment Analysis
	4. Text Classification - could it be used to identify ND?
	5. Topic Modelling
		co-occurence is the basis
		groups words into clusters 
		Topic A - {vote: 0.05, election: 0.04, ballot: 0.03}
		
	6. Network and Graph Mining - could be useful to extract data from closely related sub groups of ND
		1. Community Detection - Louvain/Walktrap, Identify clustered sub-graphs
		2. Centrality Analysis
3. ND People who post on social media may also have a filter, like a public mask. How can we understand their emoji usage here? 
4. How informative is the data from Bluesky? because it seems quite general. It feels like they speak like a neurotypical person
5. 

**Technical Challenges and Goals**
1. Can Jetstream get images? and can we deduce the image is relevant to conveying some information
2. How can we analyse the data so that it reflects the kind of database we are trying to create?
3. 

**Bluesky Architecture**
	Decentralized Identity
	Personal Data Servers
	Relay/Firehose
	AppView

**Data Extraction Pipeline**
1. Select a Dataset
2. Store as JSON 
3. 