# YouTube Video Q&A using RAG

A Python-based Retrieval-Augmented Generation (RAG) project designed to answer questions about YouTube videos using their available transcripts, LangChain, Groq and local Hugging Face embeddings.

## Features

- Extract YouTube video transcripts.
- Split transcripts into overlapping text chunks.
- Generate local embeddings and index them using FAISS.
- Retrieve relevant context for a user's question.
- Generate context-grounded answers using Groq-hosted language models.

## Architecture

```mermaid
flowchart TD
 A[YouTube Video] --> B[Transcript Extraction]
 B --> C[Text Splitting]
 C --> D[Hugging Face Embeddings]
 D --> E[FAISS Vector Store]
 Q[User Question] --> R[Similarity Search]
 E --> R
 R --> P[Prompt with Context]
 Q --> P
 P --> L[Groq LLM]
 L --> O[Answer]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | RAG pipeline orchestration |
| YouTube Transcript API | Transcript extraction |
| Hugging Face Sentence Transformers | Local text embeddings |
| FAISS | Vector indexing and similarity search |
| Groq API | LLM inference |
| Jupyter Notebook | Development and experimentation |

## Installation

Clone this repository and open its directory. Install dependencies:

```bash
pip install youtube-transcript-api langchain langchain-text-splitters langchain-community langchain-groq langchain-huggingface sentence-transformers faiss-cpu python-dotenv jupyter
```

Create a `.env` file with your API key from [Groq Console](https://console.groq.com/keys):

```env
GROQ_API_KEY=your_groq_api_key
```

Add `.env` to `.gitignore` to avoid exposing credentials.

## Usage

1. Open the project notebook and run its cells in order.
2. Set the YouTube video ID.
3. Fetch the transcript and split it into chunks (1000 characters with 200-character overlap in the example configuration).
4. Generate embeddings using `sentence-transformers/all-MiniLM-L6-v2` and create the FAISS index.
5. Retrieve relevant chunks for a question and pass them to the Groq LLM with a context-grounded prompt.

Example question: **What are the main concepts explained in this video?**

## Limitations

- Videos without accessible transcripts cannot be processed.
- Answers depend on transcript quality and retrieval relevance.
- The embedding model requires an initial download; Groq inference requires internet access and is subject to API limits.
- Generated answers may contain errors and should be checked against the original video.

