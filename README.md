# IRD Tax Intelligence & Compliance Assistant

## Overview
This project is an AI-powered tax knowledge system for Sri Lanka’s Inland Revenue Department (IRD) documents. It allows users to:

- Upload official IRD PDF documents (Corporate Income Tax, Self Employment Tax, Public Notices)
- Index and store content using semantic embeddings
- Ask natural language tax-related questions
- Receive accurate, citation-backed answers with document references
- Avoid hallucinations or speculative answers

---

## **Tech Stack**
- **Python 3.12**
- **FastAPI** – REST API framework
- **LangChain** – Retrieval-Augmented Generation (RAG) framework
- **Transformers (HuggingFace)** – FLAN-T5 model for natural language answers
- **FAISS** – Vector database for storing embeddings of PDF chunks
- **PyPDFLoader & RecursiveCharacterTextSplitter** – PDF ingestion and chunking
- **Pydantic** – Input validation for APIs
- **Nest Asyncio & Threading** – Run FastAPI smoothly in Google Colab

---

## **Setup Instructions**

1. **Clone the repo / open Colab**
2. **Install dependencies**

```bash
!pip install langchain langchain_community transformers sentence-transformers faiss-cpu fastapi uvicorn nest_asyncio pydantic requests
