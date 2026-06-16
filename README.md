# EduRAG-Intelligent-Textbook-Question-Answering-System-using-OpenAI
An AI-powered textbook question-answering system built with OpenAI, LangChain, FAISS, and Streamlit. Uses Retrieval-Augmented Generation (RAG) to provide accurate, context-aware answers from uploaded PDF textbooks while minimizing hallucinations.
# EduRAG: Intelligent Textbook Question Answering System

EduRAG is a Retrieval-Augmented Generation (RAG) application that enables users to upload textbook PDFs and ask questions in natural language. The system retrieves relevant content from the textbook using semantic search and generates accurate answers using OpenAI language models.

## Features

* Upload one or more PDF textbooks
* Automatic text extraction and chunking
* Semantic search using vector embeddings
* FAISS vector database for efficient retrieval
* OpenAI-powered question answering
* Context-aware responses with reduced hallucinations
* Interactive Streamlit user interface

## Technology Stack

* Python
* OpenAI GPT Models
* OpenAI Embeddings
* LangChain
* FAISS
* Streamlit
* PyPDF2

## Architecture

PDF Documents → Text Extraction → Text Chunking → Embeddings → FAISS Vector Store → Retrieval → OpenAI LLM → Answer Generation

## Use Cases

* Educational assistants
* Textbook-based learning
* Exam preparation
* Research document question answering
* Knowledge management systems

## Future Enhancements

* Chat history and memory
* Source page citations
* Hybrid search (BM25 + Vector Search)
* MCQ and quiz generation
* Multi-user support
* Docker deployment
* Cloud hosting

## Author

Naveen Raghav Narasimhan Krishnan
Artificial Intelligence and Data Science Engineer
