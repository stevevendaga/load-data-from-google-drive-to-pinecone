# Load Data from Google Drive to Pinecone

A workflow that automatically monitors Google Drive for new files and loads them into Pinecone vector database for retrieval-augmented generation (RAG) applications.

## Overview

This automation workflow performs the following steps:
- Monitors a specific Google Drive folder for new file uploads
- Downloads newly created files automatically
- Processes documents using AI embeddings
- Stores document vectors in Pinecone for efficient retrieval

## Features

- **Automatic Monitoring**: Continuously watches specified Google Drive folders
- **Real-time Processing**: Triggers immediately when new files are created
- **Document Processing**: Handles PDF documents with text splitting capabilities
- **Vector Storage**: Integrates with Pinecone for semantic search functionality
- **AI Embeddings**: Uses OpenAI embeddings for document vectorization

## Workflow Components

| Component | Purpose |
|-----------|---------|
| Google Drive Trigger | Monitors folder for new files |
| Download File | Retrieves file content from Drive |
| OpenAI Embeddings | Generates vector representations of documents |
| Pinecone Vector Store | Stores processed vectors in index |
| Document Loader | Converts binary files to processable documents |
| Text Splitter | Splits large documents into manageable chunks |

## Configuration

The workflow includes:
- File monitoring interval settings
- Target Pinecone index selection
- Embedding batch size configuration
- Text chunking parameters (900 tokens with 50 overlap)

## Use Cases

- Knowledge base management
- Document retrieval systems
- Research data indexing
- Automated RAG pipeline setup