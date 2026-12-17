# RAG-Based Customer Support Chatbot

A Retrieval-Augmented Generation (RAG) chatbot that answers customer support queries using information retrieved from a large-scale customer support dataset. Integrates Google's Gemini API with LangChain to generate context-aware responses and maintain conversational history for follow-up questions.

## Overview

Traditional chatbots often struggle with contextual customer queries and follow-up questions. This project explores a RAG-based approach that combines semantic search with Large Language Models (LLMs) to generate responses grounded in relevant customer support information.

The system uses a Twitter Customer Support dataset containing approximately **1.1 million records** to retrieve relevant information and provide contextual responses to user queries.

## Key Features

- **Retrieval-Augmented Generation:** Retrieves relevant information from the customer support dataset before generating responses.
- **Semantic Search:** Uses vector embeddings to identify contextually relevant documents based on user queries.
- **Conversational Memory:** Maintains recent conversation history using a sliding-window memory mechanism (`k = 5`), supporting contextual follow-up questions.
- **LLM Integration:** Uses Google's Gemini 1.5 Flash model to generate natural-language responses.
- **Context-Aware Responses:** Combines retrieved documents and conversational context to improve response relevance.
- **Customer Support Assistance:** Designed to answer common customer queries and assist with support interactions.

## Tech Stack

| Component | Technology |
|---|---|
| Language | Python |
| LLM | Google Gemini 1.5 Flash |
| LLM Orchestration | LangChain |
| Vector Database | ChromaDB |
| Embeddings | GPT4All / all-MiniLM-L6-v2 |
| Dataset | Twitter Customer Support (~1.1M records) |
| Memory | LangChain ConversationBufferWindowMemory |
| Environment | Jupyter Notebook |

## System Architecture

The project follows a retrieval-augmented generation workflow:

1. **Data Ingestion:** Loads customer support records from the Twitter Customer Support dataset.
2. **Text Processing:** Splits source documents into smaller chunks using LangChain text splitters.
3. **Embedding Generation:** Converts text chunks into vector representations using GPT4All embeddings.
4. **Vector Storage:** Stores document embeddings in ChromaDB for similarity-based retrieval.
5. **Query Processing:** Converts incoming user queries into embeddings and retrieves relevant documents.
6. **Response Generation:** Passes the retrieved context and user query to Gemini to generate a relevant response.
7. **Conversational Memory:** Maintains recent interactions to provide context for subsequent queries.

## Project Structure

```text
RAG-Chatbot/
│
├── chat bot project.ipynb       # Implementation notebook
├── sample training dataset.csv  # Sample customer support dataset
└── README.md                    # Project documentation
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/PrtmBsl/RAG-Chatbot.git
cd RAG-Chatbot
```

### 2. Install Dependencies

```bash
pip install langchain
pip install langchain-community
pip install langchain-google-genai
pip install langchain-chroma
pip install gpt4all
pip install pandas
pip install beautifulsoup4
```

### 3. Configure the Gemini API Key

Generate an API key through [Google AI Studio](https://aistudio.google.com/apikey).

Set it as an environment variable rather than hardcoding it in the notebook.

```python
import os
from getpass import getpass

os.environ["GOOGLE_API_KEY"] = getpass("Enter Google API Key: ")
```

### 4. Run the Notebook

Open `chat bot project.ipynb` using Jupyter Notebook or Google Colab and execute the cells in sequence.

## Dataset

The project uses the [Twitter Customer Support Dataset](https://www.kaggle.com/datasets/thoughtvector/customer-support-on-twitter), which contains customer-service conversations between users and companies on Twitter.

The dataset provides real-world customer queries and support interactions for exploring retrieval-based customer support automation.

## Future Improvements

- Implement more robust document preprocessing and chunking strategies.
- Optimize retrieval using metadata filtering and configurable top-k similarity search.
- Introduce conversation-aware retrieval and improved context management.
- Add a user-facing chat interface.
- Improve fallback handling for queries with insufficient retrieved context.
- Evaluate retrieval relevance and response quality using quantitative metrics.
IIIT Delhi

[GitHub](https://github.com/PrtmBsl)
