# Create a "cognitive" banking chatbot

## Build a configurable, banking-ready chatbot

This application demonstrates an abstraction of a 'Cognitive' Virtual Agent for Banking. It makes use of Watson Conversation, Watson Natural Language Understanding and Watson Rank & Retrieve (R&R). It is built using the NodeJS runtime.

By Jacob Mathew & Saurav Raiguru

## Links near the top
* Code: https://github.com/IBM/watson-banking-chatbot/
* Demo: https://ibm.box.com/s/4yj8bseru7hs2t35enn7979abspd9oly
* Video: https://ibm.box.com/s/56esr77chsuarzgmuydtn6ulven5r7ld
* Infographic: https://ibm.box.com/s/lrj3504wro7zvvws6pi6nya33less85m

## Introduction

In this developer journey we will create a Watson Conversation, Watson Natural Language Understanding and Watson Rank & Retrieve (R&R) based chatbot for multiple domains. The chatbot provides the user with:

1. Answers to common banking questions about loans, accounts, and digital banking.
2. The ability to complete various actions related to transactions, balances, and paying bills.

When the reader has completed this journey, they will understand how to:

1. Create a chatbot using Watson Conversation, written in NodeJS
2. Create a Retrieve & Rank collection for questions
3. Add enhanced natural language understanding to the chatbot
4. Use open APIs and libraries that interact with the banking domain

## Flow

![](https://github.com/IBM/watson-banking-chatbot/blob/master/doc/source/images/architecture.png)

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

## Quickly create an enterprise ready Digital Assistant with Watson Conversation & Watson Retrieve n Rank​
Today, chatbots have become ubiquitous and in the process have become more of novelty than actually solving a consumer use case or problem. We plan to use the best of potential and right set of products into a chatbot, to make the usage of a digital assistant important to solve enterprise customer problems.​

With our journey, it enables you to create your Conversation workspace and Retrieve & Rank collections consisting of unstructured content to answer queries, and further extend this solution not limiting to Financial industry, but also Telecom and Insurance sectors.​
​
Additionally, this journey can be exposed to enterprise systems for use cases of integrating with an existing CRM database, ERP, to store, modify and read information — allowing us to make changes for a user and track their activity.​
​
Please try out the entire journey [Digital Assistant]() which includes [git code](https://github.com/IBM/watson-banking-chatbot), simple deployment button & steps, and more on configurations.

# Links

* [NodeJS](https://nodejs.org/en/): Open Source lightweight Javascript runtime 

* [India Stack](https://indiastack.org/): India specific APIs based on Aadhaar, that allows businesses do a paper-less identify verification.
