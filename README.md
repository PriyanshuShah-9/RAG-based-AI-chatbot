# RAG-based-AI-chatbot
This project implements a Retrieval-Augmented Generation (RAG) chatbot that combines document retrieval with a Large Language Model (LLM) to produce accurate, context-aware responses.
<img width="1670" height="630" alt="image" src="https://github.com/user-attachments/assets/13bcabb1-c026-4a62-a30e-6df7efeccf3c" />

### 🏗️ Architecture Overview
The chatbot follows a RAG pipeline, which enhances LLM responses by grounding them in external knowledge.

##### 1. Document Ingestion
Source documents are loaded (PDFs, text files, etc.).
Text is split into smaller chunks for efficient retrieval.
Each chunk is converted into vector embeddings using an embedding model.

##### 2. Vector Store
Embeddings are stored in a vector database (e.g., FAISS/Chroma).
This enables fast similarity search based on user queries.

##### 3. Query Processing
User input is embedded using the same embedding model.
The vector database retrieves the most relevant document chunks.

##### 4. Context Augmentation
Retrieved chunks are combined with the user query.
This augmented context is passed to the LLM.

##### 5. Response Generation
The LLM generates a final answer grounded in the retrieved context.
This reduces hallucinations and improves factual accuracy.

### 🔄 High-Level Flow
User Query
   ↓
Embedding Model
   ↓
Vector Database (Similarity Search)
   ↓
Relevant Context
   ↓
LLM (Prompt + Context)
   ↓
Final Answer

### ✅ Key Benefits
Improves accuracy with domain-specific knowledge
Scales well with large document collections
Keeps LLM responses grounded and explainable
