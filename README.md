# MediVault AI

A privacy-first medical knowledge base that enables hospital doctors to query 
patient records and medical documents through a conversational chat interface. 
Fully deployed on local infrastructure — zero data leaves the premises.

> This repository documents the architecture and features of MediVault AI.
> Source code is private (Client Work).

## The Problem It Solves

Doctors traditionally had to manually browse through large volumes of patient 
files and medical documents to find specific information. MediVault AI lets them 
simply ask questions in natural language and get instant, accurate answers.

## How It Works

1. Medical documents are uploaded via the FastAPI admin panel
2. Documents are embedded locally using Ollama and stored in Weaviate
3. Neo4j handles knowledge graph relationships between medical entities
4. Doctors query patient data through the OpenWebUI chat interface
5. Mistral-24B processes the query with LLaMA 3.3 as cost-optimized fallback
6. Flowise orchestrates the full RAG pipeline end-to-end

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| Chat Interface | OpenWebUI |
| RAG Orchestration | Flowise |
| LLM | Mistral-24B, LLaMA 3.3 (fallback) |
| Local Embeddings | Ollama |
| Vector Database | Weaviate |
| Knowledge Graph | Neo4j |
| Admin Panel | FastAPI |
| Deployment | Docker (fully on-premises) |

## Key Features

- Fully local deployment — no data sent to external servers
- Dual-model strategy with cost-optimized fallback
- Doctor-facing conversational chat interface via OpenWebUI
- FastAPI admin panel for document ingestion and removal
- On-premises vector search with Weaviate
- Knowledge graph relationships via Neo4j
- Production MVP serving 100+ concurrent users

## Architecture

- **OpenWebUI** — Chat interface used by hospital doctors
- **Flowise** — RAG pipeline orchestration
- **Ollama** — Local embedding generation
- **Weaviate** — Vector storage and similarity search
- **Neo4j** — Medical entity knowledge graph
- **FastAPI** — Admin panel for document management
- **Docker** — Full on-premises containerized deployment
