#  RAG System

A Retrieval-Augmented Generation (RAG) application built with **Python**, **Streamlit**, and **LangChain** that allows users to chat with their documents using advanced AI-powered retrieval and generation techniques.

The system leverages **OpenAI Embeddings** for semantic vector generation, **Hugging Face Sentence Transformers** for retrieval, and **Mistral AI** for generating accurate and context-aware responses.

---

## Features

- PDF Document Processing
- Semantic Search using Vector Embeddings
- AI-Powered Question Answering
- Retrieval-Augmented Generation (RAG)
- Vector Storage with FAISS & ChromaDB
- Interactive Streamlit Interface
- Context-Aware Responses
- Efficient Document Chunking and Retrieval

---

## Tech Stack

### Frontend
- Streamlit

### Backend
- Python

### AI & Machine Learning

#### Embeddings
- OpenAI Embeddings

#### Retrieval
- Hugging Face Sentence Transformers

#### Vector Database
- FAISS
- ChromaDB

#### LLM
- Mistral AI

#### Framework
- LangChain

---

## Workflow

```text
PDF Documents
      │
      ▼
Document Loading
      │
      ▼
Text Chunking
      │
      ▼
OpenAI Embeddings
      │
      ▼
Vector Database
 (FAISS / ChromaDB)
      │
      ▼
User Query
      │
      ▼
Hugging Face Retriever
      │
      ▼
Relevant Context
      │
      ▼
Mistral AI
      │
      ▼
Generated Answer
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/yashraj9546/RAG_SYSTEM.git
cd RAG_SYSTEM
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Environment

#### Windows

```bash
.venv\Scripts\activate
```

#### Linux / macOS

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
MISTRAL_API_KEY=your_mistral_api_key
```

---

## Running the Application

```bash
streamlit run app.py
```

After running the command, open the local URL provided by Streamlit in your browser.

---

## Dependencies

```text
mistralai
langchain
langchain-community
langchain-core
langchain-mistralai
python-dotenv
faiss-cpu
sentence-transformers
numpy
pandas
requests
streamlit
pypdf
chromadb
```

---

## Use Cases

- Chat with PDFs
- Research Assistance
- Document Analysis
- Knowledge Base Search
- Internal Documentation Q&A
- Educational Content Exploration

---

## Future Improvements

- Multi-PDF Support
- Chat History Memory
- Source Citations
- Hybrid Search
- User Authentication
- Cloud Deployment
- Streaming Responses

---

## Author

**Yash Raj**

GitHub: https://github.com/yashraj9546

---

## Acknowledgements

- OpenAI for embedding models
- Hugging Face for retrieval models
- Mistral AI for language generation
- LangChain for orchestration
- Streamlit for the user interface
- FAISS and ChromaDB for vector search

---

## 📜 License

This project is licensed under the MIT License.

If you find this project useful, consider giving it a ⭐ on GitHub.
