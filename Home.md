# Short Name

Create a "cognitive" banking chatbot

# Short Description

Create a banking chatbot with conversation, natural language understanding, anger detection and answer discovery from FAQ documents.

# Offering Type

Cognitive

# Introduction

Built for developers familiar with JavaScript and Node.js that are interested in making a web UI chatbot with cognitive abilities. This journey will make use of the Watson Node.js SDK to include conversation interaction, anger detection, natural language understanding, and answer discovery from a collection of FAQ documents. Built as a fictional financial institution, this app calls out to simple banking services code as an example of how to include external information in a conversation.

# Authors

By Jacob Mathew, Saurav Raiguru and Mark Sturdevant

# Code

* https://github.com/IBM/watson-banking-chatbot

# Demo

N/A

# Video

* TODO

# Overview

In this developer journey, we will create a chatbot using Node.js and Watson Conversation. The Conversation flow will be enhanced by using Natural Language Understanding to identify entities and using Tone Analyzer to detect customer emotions. For FAQs, a call to the Discovery service will use passage retrieval to pull answers from a collection of documents.

When the reader has completed this journey, they will understand how to:

 * Create a chatbot that converses via a web UI using Watson Conversation and Node.js
 * Use Watson Discovery with passage retrieval to find answers in FAQ documents
 * Use Watson Tone Analyzer to detect emotion in a conversation
 * Identify entities with Watson Natural Language Understanding

# Flow

![](https://github.com/IBM/watson-banking-chatbot/blob/master/doc/source/images/wbc-arch.png)

1. The user writes a query about a service to the chatbot​
2. The orchestrator accepts query, saves the user context & starts a REST call with the Cognitive APIs.​
3. Depending on the nature of the query (long /Short tail), the answer is provided by either Watson Conversation API or Watson Retrieve and Rank​
4. Further to answering user queries, the agent can also be connected to Third party APIs such as India Stack (Aadhaar) for authentication required for verifying identify, e-sign, purchases etc. ;language translation APIs for localization.​
5. Orchestrator can be further exposed to enterprise systems such as CRM, warehouses, ERP etc. for contextual content.​

## Included components

* [Watson Conversation](https://console.ng.bluemix.net/catalog/services/conversation): Watson Conversation allows you to quickly build, test and deploy a bot or virtual agent across mobile devices, messaging platforms with the help of a visual dialog builder.

* [Watson Retrieve n Rank](https://console.ng.bluemix.net/catalog/services/retrieve-and-rank): Retrieve and Rank can extract relevant information from a dense collection of documents using machine learning. For example a contact center agent can also quickly find answers to improve average call handle times.

* [Watson Natural Language Understanding](https://console.ng.bluemix.net/catalog/services/natural-language-understanding): Analyzes text to extract meta-data from content such as concepts, entities, keywords, categories, sentiment, emotion, relations, semantic roles, using natural language understanding.

* [Watson Tone Analyzer](https://console.ng.bluemix.net/catalog/services/tone-analyzer): This service uses linguistic analysis to detect & understand communication/conversation tones in written text and then respond to customers appropriately at scale.

## Featured technologies

* [Cognitive](https://developer.ibm.com/watson/): Watson is a cognitive technology that can think like a human.

# Blog

* N/A

# Links

* [NodeJS](https://nodejs.org/en/): Open Source lightweight Javascript runtime 
* [India Stack](https://indiastack.org/): India specific APIs based on Aadhaar, that allows businesses do a paper-less identify verification.
* Code: https://github.com/IBM/watson-banking-chatbot/
* Demo: https://ibm.box.com/s/4yj8bseru7hs2t35enn7979abspd9oly
* Video: https://ibm.box.com/s/56esr77chsuarzgmuydtn6ulven5r7ld
* Infographic: https://ibm.box.com/s/lrj3504wro7zvvws6pi6nya33less85m
