# Short Name

Create a cognitive banking chatbot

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

* N/A

# Video

* https://www.youtube.com/watch?v=Jxi7U7VOMYg

# Overview

In this developer journey, we will create a chatbot using Node.js and Watson Conversation. The Conversation flow will be enhanced by using Natural Language Understanding to identify entities and using Tone Analyzer to detect customer emotions. For FAQs, a call to the Discovery service will use passage retrieval to pull answers from a collection of documents.

When the reader has completed this journey, they will understand how to:

 * Create a chatbot that converses via a web UI using Watson Conversation and Node.js
 * Use Watson Discovery with passage retrieval to find answers in FAQ documents
 * Use Watson Tone Analyzer to detect emotion in a conversation
 * Identify entities with Watson Natural Language Understanding

# Flow

![](https://github.com/IBM/watson-banking-chatbot/blob/master/doc/source/images/architecture.png)

1. The FAQ documents are added to the Discovery collection.
2. The user interacts with a chatbot via the app UI.
3. User input is processed with Tone Analyzer to detect anger. An anger score is added to the context.
4. User input is processed with Natural Language Understanding (NLU). The context is enriched with NLU-detected entities and keywords (e.g., a location).
5. The input and enriched context is sent to Conversation. Conversation recognizes intent, entities and dialog paths. It responds with a reply and/or action.
6. Optionally, a requested action is performed by the app. This may include one of the following:
   * Lookup additional information from bank services to append to the reply
   * Use Discovery to reply with an answer from the FAQ documents


# Included components

* [Watson Conversation](https://www.ibm.com/watson/developercloud/conversation.html): Build, test and deploy a bot or virtual agent across mobile devices, messaging platforms, or even on a physical robot.
* [Watson Discovery](https://www.ibm.com/watson/developercloud/discovery.html): A cognitive search and content analytics engine for applications to identify patterns, trends, and actionable insights.
* [Watson Tone Analyzer](https://www.ibm.com/watson/developercloud/tone-analyzer.html): Uses linguistic analysis to detect communication tones in written text.
* [Watson Natural Language Understanding](https://www.ibm.com/watson/developercloud/natural-language-understanding.html): Natural language processing for advanced text analysis.

# Featured technologies

* [Cognitive](https://developer.ibm.com/watson/): Watson is a cognitive technology that can think like a human.
* [Node.js](https://nodejs.org/en/): An asynchronous event driven JavaScript runtime, designed to build scalable applications.

# Blog

* https://developer.ibm.com/code/?p=16409&preview=true

# Links

* [Overview of the IBM Watson Conversation service](https://www.ibm.com/watson/developercloud/doc/conversation/index.html): Create an application that understands natural-language input and use machine learning to respond to customers in a way that simulates a conversation between humans.

* [Overview of the IBM Watson Discovery service](https://www.ibm.com/watson/developercloud/discovery.html): Extract value from unstructured data by converting, normalizing, enriching it.

