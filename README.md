# 🛍️ Smart Product Search with LangChain Self Query Retriever

An **AI-powered product search engine** built using **LangChain's Self Query Retriever** + **Azure OpenAI GPT**.  
This project allows you to **search products intelligently** by combining **semantic similarity search** and **structured metadata filtering**.

---

## 🚀 Features
- ✅ **Natural Language Search** — ask queries like *"show me wireless earbuds under $50 with rating above 4.0"*  
- ✅ **Metadata-Aware Filters** — filter by price, rating, color, brand, and more  
- ✅ **Azure OpenAI + LangChain** — powered by **GPT-4 / GPT-35**  
- ✅ **Chroma Vector Store** — efficient vector similarity search  
- ✅ **Fully Reproducible Notebook** — perfect for learning + blogging  

---

## 🔧 Installation

```bash
git clone https://github.com/mahnoorakhtar9015/langchain-smart-product-search-selfquery.git
pip install -r requirements.txt
```

## ⚙️ Environment Setup

Create a .env file in the project root:

```python
AZURE_OPENAI_API_KEY=your_azure_openai_key
AZURE_OPENAI_ENDPOINT=https://<your-resource>.openai.azure.com/
AZURE_OPENAI_API_VERSION=2024-02-15-preview
```

## ▶️ Run the Demo
Option 1 — Jupyter Notebook

```bash
jupyter notebook langchain_selfquery_retriever.ipynb
```

## 📌 Tech Stack

LangChain — LLM Orchestration

Azure OpenAI GPT — LLM for generating structured filters

ChromaDB — Vector database for storing & retrieving embeddings

Python 3.10+