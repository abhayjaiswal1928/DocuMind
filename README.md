# DocuMind – AI Assistant for Academic and Policy Documents

DocuMind is an AI-powered document assistant designed to help students find information in lengthy academic and policy documents, including syllabi, university circulars, rulebooks, and guidelines.

Users upload a PDF and ask questions in natural language. A Retrieval-Augmented Generation (RAG) pipeline retrieves relevant document passages and uses them to ground answers. Answers include source-page references so users can verify the information.

## Problem

Finding one specific rule or detail in a long PDF can require manually searching many pages. Keyword search can also miss relevant passages when the wording of a question differs from the document. DocuMind aims to make document research conversational, faster, and easier to verify.

## Features

- Upload academic and policy PDF documents.
- Split extracted document text into chunks for retrieval.
- Generate embeddings for document passages.
- Retrieve relevant passages for a user's question.
- Generate context-grounded answers using an LLM.
- Display source-page references with answers.
- Provide a React-based chat interface.
- Store document metadata and chat history in PostgreSQL.

## Technology Stack

- **Language:** Python
- **Backend:** FastAPI
- **Frontend:** React.js
- **Database:** PostgreSQL
- **AI:** Large Language Models (LLMs), Retrieval-Augmented Generation (RAG)
- **Retrieval pipeline:** Text chunking, embeddings, and semantic retrieval
- **Version control:** Git and GitHub

## How It Works

1. A user uploads a PDF document.
2. The backend extracts text and preserves page information.
3. Extracted text is divided into smaller chunks.
4. Embeddings are generated for the chunks and made available to the retrieval layer.
5. The user's question is processed and relevant passages are retrieved.
6. The retrieved context is supplied to the LLM to generate an answer.
7. The response is returned with source-page references.
8. Document metadata and chat history are stored in PostgreSQL.

## Architecture Overview

```text
PDF Upload
    |
    v
FastAPI Backend ---> PDF Text Extraction
                           |
                           v
                     Text Chunking
                           |
                           v
                  Embedding Generation
                           |
                           v
                    Retrieval Layer
                           ^
                           |
React Chat ---> User Question
                           |
                           v
                   Relevant Context
                           |
                           v
                    LLM Response
                           |
                           v
             Answer + Source Page References
                           |
                           v
                    React Interface

PostgreSQL: document metadata and chat history
```

## Repository Structure

The following is a suggested structure. Update it to match the actual implementation before publishing.

```text
DocuMind/
├── backend/
│   ├── main.py
│   ├── routes/
│   ├── services/
│   ├── models/
│   ├── database/
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── services/
│   └── package.json
├── docs/
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- Node.js and npm
- PostgreSQL
- An API key for the LLM provider used by your implementation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_GITHUB_USERNAME/DocuMind-AI-Document-Assistant.git
cd DocuMind-AI-Document-Assistant
```

### 2. Set up the backend

```bash
cd backend
python -m venv venv
```

Activate the environment:

**Windows**
```bash
venv\Scripts\activate
```

**macOS/Linux**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file using the variable names required by your application. For example:

```env
DATABASE_URL=your_postgresql_connection_string
LLM_API_KEY=your_llm_api_key
```

Do not commit `.env` or real credentials to GitHub. Keep `.env.example` free of secrets.

### 4. Start the backend

```bash
uvicorn main:app --reload
```

### 5. Set up and start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

> **Implementation note:** These are conventional setup commands. Confirm the actual entry point, environment-variable names, dependency files, and scripts in your source code before treating this guide as final.

## Database

PostgreSQL stores document metadata and chat history. The exact table design and migrations should be documented here once the implemented schema is available.

## Future Improvements

- Support additional document formats.
- Search across multiple uploaded documents.
- Add hybrid retrieval to combine keyword and semantic search.
- Improve citation accuracy and retrieval evaluation.
- Add authentication and per-user document libraries.
- Add document summaries and question generation.
- Deploy the application to a cloud platform.


