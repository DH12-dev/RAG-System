# RAG - Retrieval Augmented Generation

## About the Project

This project implements a simple Retrieval-Augmented Generation (RAG) system that allows users to retrieve information from documents and generate answers using a Large Language Model (LLM).

The system processes documents, splits them into smaller chunks, and uses the relevant information to generate contextual responses to user queries.

## Features

- Document loading and processing
- Text chunking
- Retrieval of relevant document content
- AI-generated answers based on retrieved information
- Integration with a local LLM using Ollama
- Python-based implementation

## Technologies Used

- Python
- Ollama
- Large Language Models (LLM)
- Git & GitHub
- UV (Python package and project manager)

## Project Structure

```text
RAG/
├── docs/               # Documents used as knowledge sources
├── src/
│   └── rag/            # Project source code
├── pyproject.toml       # Project configuration and dependencies
├── uv.lock             # Dependency lock file
├── .gitignore          # Files excluded from Git
└── README.md            # Project documentation
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

### 2. Install UV

```bash
pip install uv
```

### 3. Install project dependencies

```bash
uv sync
```

### 4. Install Ollama

Download and install Ollama from:

[https://ollama.com/](https://ollama.com/)

### 5. Download the required model

```bash
ollama pull llama3.2
```

*Replace the model name with the model configured in your project.*

## Usage

1. Add your documents to the `docs/` folder.
2. Start Ollama and ensure the required model is available.
3. Run the Python application.
4. Enter your question.
5. The system retrieves relevant document content and generates an answer.

## How RAG Works

1. **Document Loading:** Load documents from the source folder.
2. **Text Splitting:** Divide documents into smaller chunks.
3. **Retrieval:** Find relevant chunks based on the user's query.
4. **Augmentation:** Provide retrieved information to the LLM as context.
5. **Generation:** Generate an answer using the provided context.
