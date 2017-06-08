# Short Name

Create a "cognitive" banking chatbot

# Short Description

Create a banking chatbot with conversation, natural language understanding, anger detection and answer discovery from FAQ documents.

# Offering Type

Cognitive

# Introduction

Built for developers familiar with JavaScript and Node.js that are interested in making a web UI chatbot with cognitive abilities. This journey makes use of the Watson Node.js SDK to include conversation interaction, anger detection, natural language understanding, and answer discovery. FAQ answers are discovered from a collection of FAQ documents. Built as a fictional financial institution, this app calls out to simple banking services code as an example of how to include external business data in a conversation response.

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

# Included components

* [Watson Conversation](https://www.ibm.com/watson/developercloud/conversation.html): Build, test and deploy a bot or virtual agent across mobile devices, messaging platforms, or even on a physical robot.
* [Watson Discovery](https://www.ibm.com/watson/developercloud/discovery.html): A cognitive search and content analytics engine for applications to identify patterns, trends, and actionable insights.
* [Watson Tone Analyzer](https://www.ibm.com/watson/developercloud/tone-analyzer.html): Uses linguistic analysis to detect communication tones in written text.
* [Watson Natural Language Understanding](https://www.ibm.com/watson/developercloud/natural-language-understanding.html): Natural language processing for advanced text analysis.

# Featured technologies

* [Cognitive](https://developer.ibm.com/watson/): Watson is a cognitive technology that can think like a human.
* [Node.js](https://nodejs.org/en/): An asynchronous event driven JavaScript runtime, designed to build scalable applications.

# Blog

* N/A

# Links

* Video: https://ibm.box.com/s/56esr77chsuarzgmuydtn6ulven5r7ld
* Infographic: https://ibm.box.com/s/lrj3504wro7zvvws6pi6nya33less85m
