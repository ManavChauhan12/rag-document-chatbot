# RAG-based Document Q&A Chatbot

## Overview
A Retrieval-Augmented Generation (RAG) pipeline that answers natural 
language queries from uploaded PDF documents using LangChain and FAISS.

## Tech Stack
- Python, LangChain
- FAISS (Vector Store)
- Sentence Transformers
- OpenAI GPT-3.5 API
- Streamlit

## Results
- Reduced hallucinations by grounding responses in retrieved context
- Supports multi-document upload and conversational follow-up queries

## Key Features
- PDF document chunking and embedding pipeline
- FAISS vector store for semantic similarity search
- GPT-3.5 for context-aware answer generation
- Interactive Streamlit chatbot interface

## How It Works
1. Upload PDF → document is chunked into passages
2. Passages are embedded using sentence-transformers
3. User query is embedded and matched via FAISS
4. Top matching chunks sent to GPT-3.5 for answer generation
