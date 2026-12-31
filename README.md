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
## Installation

Follow these steps to set up the project on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/Shaikh-Raunak/PDF-RAG-Assistant-.git
```

### 2. Navigate to the Project Folder

```bash
cd PDF-RAG-Assistant-
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

For Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install Required Dependencies

```bash
pip install -r requirements.txt
```

## API Key Configuration

This project uses the Groq API for answer generation.

1. Create an account on the [Groq Console](https://console.groq.com/).
2. Generate your own API key.
3. Create a file named `.env` in the project folder.
4. Add the following line:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Replace `your_groq_api_key_here` with your actual API key.

## PDF Document Requirement

This project allows users to ask questions based on the content of PDF documents.

The PDF document is not included in this repository.

To use the project:

1. Keep your own PDF document on your local machine.
2. Open the RAG notebook.
3. Locate the PDF file path in the document-loading section.
4. Replace the existing path with the path to your own PDF file.
5. Run the notebook cells.

The system will load the PDF, split its content into smaller chunks, generate embeddings, and store them in ChromaDB for retrieval.

## Project Structure

```text
PDF-RAG-Assistant/
│
├── RAG_Pipeline .ipynb   # Main RAG implementation
├── README.md             # Project documentation
├── requirements.txt      # Required Python libraries
├── .gitignore            # Files excluded from Git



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