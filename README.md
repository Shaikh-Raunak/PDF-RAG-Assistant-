# PDF RAG Assistant

A Retrieval-Augmented Generation (RAG) application that answers questions from PDF documents using LangChain, ChromaDB, Sentence Transformers, and Groq.

## Features

- Loads PDF documents using `PyPDFLoader`
- Splits documents into smaller overlapping chunks
- Creates embeddings using the `all-MiniLM-L6-v2` model
- Stores embeddings in ChromaDB
- Retrieves relevant document chunks through semantic search
- Generates answers using Groq LLM

## Technologies Used

- Python
- Jupyter Notebook
- LangChain
- Sentence Transformers
- ChromaDB
- PyPDF
- Groq API

## Workflow

```text
PDF Documents → Text Chunks → Embeddings → ChromaDB → Retrieval → LLM Answer
```

## API Key Setup

Create a `.env` file in the project folder and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

The application loads this key from the `.env` file. Never upload the `.env` file or expose your API key on GitHub.

## Example Question

```python
answer = generate_output(
    "What is Retrieval-Augmented Generation?",
    rag_retriever,
    llm
)

print(answer)
```

## Author

Raunak