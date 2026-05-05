# rag-private-pdf-summarizer

## Project Overview
A full-stack, AI-driven web application that allows users to upload custom PDF documents and interact with them through a conversational chatbot interface. By leveraging Large Language Models and a Retrieval-Augmented Generation (RAG) architecture, the application comprehends complex document content and provides highly accurate, context-aware answers to user queries.
This project bridges the gap between static documents and interactive data retrieval, providing a scalable template for customer service, educational tools, and enterprise document management.

## Technology Stack
- **Languages:** Python, JavaScript, HTML, CSS
- **Web Framework:** Flask
- **AI Framework:** LangChain
- **Large Language Models:** IBM watsonx, Meta Llama
- **Machine Learning Tooling:** HuggingFace Embeddings
- **Data Processing and Storage:** Chroma Vector Database, PyPDFLoader, RecursiveCharacterTextSplitter

## Key Features
- **Contextual Question Answering:** Users can ask specific questions about an uploaded PDF, and the bot retrieves the exact information required.
- **Conversational Memory:** The system maintains chat history to understand follow-up questions and natural conversational flow.
- **Interactive Interface:** A fully responsive, accessible web interface designed for a seamless user experience, featuring dynamic message rendering and theme toggling.

## Technical Architecture
1. **Document Ingestion:** Extracts raw text from uploaded files using PyPDFLoader.
2. **Data Processing:** Intelligently segments large documents into optimized text chunks using LangChain's RecursiveCharacterTextSplitter, maintaining semantic context without exceeding token limits.
3. **Vector Search:** Generates dense text embeddings utilizing pre-trained HuggingFace models and indexes them in a local Chroma vector database for high-speed similarity search.
4. **Language Model Integration:** Configures Meta Llama models through the IBM watsonx platform within a Conversational Retrieval Chain to generate precise, hallucination-free responses based strictly on the provided context.
