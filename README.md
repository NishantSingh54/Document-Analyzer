# RAG Project – Retrieval-Augmented Generation

An AI-powered document question-answering system built using LangChain, Google Gemini, Hugging Face embeddings, ChromaDB, and Streamlit.

The application retrieves relevant information from documents and generates context-aware responses using a Large Language Model (LLM), reducing hallucinations and improving response relevance.

## Features

- AI-powered document question answering
- Retrieval-Augmented Generation (RAG)
- PDF and text document processing
- Semantic search using Hugging Face embeddings
- Vector storage using ChromaDB
- Maximal Marginal Relevance (MMR) retrieval
- Google Gemini LLM integration
- Context-aware response generation
- Interactive Streamlit user interface
- Environment-based API key management

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | RAG pipeline and LLM orchestration |
| Google Gemini | Response generation |
| Hugging Face | Embedding generation |
| Sentence Transformers | Semantic text embeddings |
| ChromaDB | Vector database |
| Streamlit | User interface |
| Python-dotenv | Environment variable management |
| uv | Python package and environment management |

## System Architecture

```text
PDF / Text Documents
         |
         v
   Document Loading
         |
         v
     Text Chunking
         |
         v
 Hugging Face Embeddings
         |
         v
      ChromaDB
         |
         v
    MMR Retriever <--- User Question
         |
         v
    Relevant Context
         |
         v
    Prompt Template
         |
         v
     Google Gemini
         |
         v
    Generated Answer
         |
         v
     Streamlit UI
```

## Project Structure

```text
RAG-Project/
|
|-- document loaders/
|   |-- GRU.pdf
|   |-- deeplearning.pdf
|   |-- notes.txt
|   |-- page.py
|   |-- pdf.py
|   |-- test.py
|
|-- vector store/
|   |-- DB.py
|
|-- app.py
|-- main.py
|-- create_database.py
|-- requirements.txt
|-- pyproject.toml
|-- uv.lock
|-- .gitignore
|-- README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/NishantSingh54/RAG-Project.git
cd RAG-Project
```

### 2. Install dependencies

Using uv:

```bash
uv sync
```

Alternatively, using pip:

```bash
python -m venv .venv
```

Activate the virtual environment on Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the root directory:

```env
GOOGLE_API_KEY=your_gemini_api_key
```

Get your Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

Never commit your API keys to GitHub.

### 4. Create the vector database

```bash
python create_database.py
```

This step prepares the document embeddings and vector database required for retrieval.

### 5. Run the application

```bash
python -m streamlit run app.py
```

Alternatively, using uv:

```bash
uv run streamlit run app.py
```

Open the application in your browser:

```text
http://localhost:8501
```

## How It Works

1. Documents are loaded from PDF and text files.
2. Document content is divided into smaller chunks.
3. Hugging Face generates semantic embeddings.
4. Embeddings are stored in ChromaDB.
5. The user submits a question through the Streamlit interface.
6. The MMR retriever retrieves relevant and diverse document chunks.
7. Retrieved context and the user question are passed to Google Gemini.
8. The LLM generates a context-aware response.

## Retrieval Configuration

The project uses the following embedding model:

```text
sentence-transformers/all-mpnet-base-v2
```

MMR retrieval configuration:

| Parameter | Value |
|---|---|
| Search type | MMR |
| k | 4 |
| fetch_k | 10 |
| lambda_mult | 0.5 |

Maximal Marginal Relevance helps balance relevance and diversity when retrieving document chunks.

## Example Use Cases

- Intelligent document assistants
- Educational question-answering systems
- Enterprise knowledge bases
- Research assistants
- Technical documentation assistants
- AI-powered information retrieval

## Future Enhancements

- Dynamic PDF and document uploads
- Conversational memory
- Source citations and page references
- Hybrid search
- Document reranking
- Multi-document question answering
- FastAPI backend integration
- Docker containerization
- Cloud deployment
- RAG evaluation and performance monitoring

## Learning Outcomes

This project demonstrates practical knowledge of:

- Generative AI and Large Language Models
- Retrieval-Augmented Generation
- Natural Language Processing
- Vector databases and semantic search
- Prompt engineering
- Document processing
- LLM integration
- AI application development

## Author

**Nishant Singh**

B.Tech Computer Science and Engineering – Artificial Intelligence and Machine Learning

GitHub: [NishantSingh54](https://github.com/NishantSingh54)

---

If you find this project useful, consider giving the repository a star.
