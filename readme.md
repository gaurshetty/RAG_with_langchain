# RAG with LangChain

This project demonstrates a local Retrieval-Augmented Generation (RAG) workflow with LangChain. PDF documents are loaded from a local folder, split into text chunks, converted into embeddings, and stored in a persistent Chroma vector database. A retrieval chain then searches that database and sends the relevant context to an OpenAI chat model to answer questions.

## Features

- Load multiple PDF files from `docs_dir`
- Split documents into overlapping chunks
- Create embeddings with Hugging Face sentence-transformer models
- Persist embeddings locally with Chroma
- Retrieve relevant document passages for a query
- Generate answers with OpenAI GPT-4o Mini
- Return source-document metadata for traceability

## Project Structure

```text
RAG_with_LangChain/
|-- docs_dir/
|   |-- 6. Evolution.pdf
|   `-- 12. Ecosystem.pdf
|-- vector_db/
|   `-- Persistent Chroma database files
|-- langchain_rag_ingestion.ipynb
|-- langchain_rag_retrieval.ipynb
|-- requirements.txt
|-- .env.example
|-- .env                 # Local secrets; not committed
`-- readme.md
```

## How It Works

### 1. Ingestion

`langchain_rag_ingestion.ipynb` performs document ingestion:

1. Loads PDF files with `PyPDFLoader`.
2. Splits text into chunks of 2,000 characters with a 500-character overlap.
3. Generates embeddings using `HuggingFaceEmbeddings`.
4. Stores the chunks and embeddings in the `document_collection` collection inside `vector_db`.

### 2. Retrieval

`langchain_rag_retrieval.ipynb` performs question answering:

1. Loads the existing Chroma collection.
2. Uses the collection as a LangChain retriever.
3. Sends the retrieved context and query to `ChatOpenAI` using `gpt-4o-mini`.
4. Uses a `stuff` RetrievalQA chain.
5. Prints the generated answer and source-document metadata.

## Prerequisites

- Python 3.10 or newer
- An OpenAI API key
- Jupyter Notebook or JupyterLab
- Internet access for the first run, because Hugging Face downloads the embedding model and OpenAI requires API access

Python 3.12 is used by the saved notebook metadata in this project.

## Setup

Open a terminal in the project directory.

### 1. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

Command Prompt:

```bat
python -m venv venv
venv\Scripts\activate.bat
```

macOS or Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

```powershell
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install jupyter python-dotenv
```

`python-dotenv` is used to load the API key from `.env`.

### 3. Configure the OpenAI API key

Copy the example environment file:

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

macOS or Linux:

```bash
cp .env.example .env
```

Open `.env` and replace the empty value:

```dotenv
OPENAI_API_KEY=your-openai-api-key
```

Do not commit `.env` or share your API key.

## Execution

Run Jupyter from the project directory:

```powershell
jupyter notebook
```

### Step 1: Build the vector database

Open `langchain_rag_ingestion.ipynb` and run all cells.

The ingestion notebook:

- Reads PDF files from `docs_dir`
- Creates or updates the persistent collection in `vector_db`
- Uses collection name `document_collection`

Before rerunning ingestion, replace or add PDF files in `docs_dir` as needed.

### Step 2: Ask questions

Open `langchain_rag_retrieval.ipynb` and run all cells.

The notebook loads `OPENAI_API_KEY` from `.env`, connects to the existing Chroma database, and answers queries such as:

```python
query = "What does the document say about Adaptive Radiation?"
```

You can change `query` to ask other questions about the loaded documents. The notebook also prints the metadata of the source documents used for the answer.

## Configuration

Key settings are defined directly in the notebooks:

| Setting | Default | Location |
|---|---:|---|
| Document directory | `docs_dir` | Ingestion notebook |
| Vector database directory | `vector_db` | Both notebooks |
| Collection name | `document_collection` | Both notebooks |
| Chunk size | `2,000` characters | Ingestion notebook |
| Chunk overlap | `500` characters | Ingestion notebook |
| Embedding model | Hugging Face default | Both notebooks |
| Chat model | `gpt-4o-mini` | Retrieval notebook |
| Retrieval chain | `stuff` | Retrieval notebook |

## Example Workflow

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip install jupyter python-dotenv
Copy-Item .env.example .env
# Add OPENAI_API_KEY to .env
jupyter notebook
```

Then run both notebooks in order:

1. `langchain_rag_ingestion.ipynb`
2. `langchain_rag_retrieval.ipynb`

## Troubleshooting

### `OPENAI_API_KEY` is missing

Confirm that `.env` exists in the project root and contains a valid key:

```dotenv
OPENAI_API_KEY=your-openai-api-key
```

### No documents are loaded

Ensure PDF files are inside `docs_dir` and have the `.pdf` extension.

### The vector database is missing or empty

Run every cell in `langchain_rag_ingestion.ipynb` before running retrieval. Confirm that `vector_db` is in the project root.

### Hugging Face model download fails

Verify your internet connection. The default embedding model is downloaded on the first run and may require a `HF_TOKEN` for higher Hugging Face Hub limits.

### PDF loading or extraction fails

Make sure `unstructured`, `unstructured[pdf]`, and the PDF dependencies from `requirements.txt` installed successfully. Text extraction quality may vary for scanned or image-only PDFs.
