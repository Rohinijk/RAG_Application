# RAC Application - Retrieval-Augmented Generation Pipeline

A custom RAG (Retrieval-Augmented Generation) application that combines document retrieval with AI-powered response generation using Ollama and Chroma DB.

## Project Overview

This application implements a complete RAG pipeline with the following components:

1. **Custom RAG Pipeline**: Orchestrates the retrieval and generation process
2. **Vector Database Integration**: Uses Chroma DB for semantic document storage and retrieval
3. **LLM Integration**: Uses Ollama with Llama models for embeddings and text generation
4. **FastAPI Server**: RESTful API for handling user queries and document management

## Features

- **Document Management**: Add, store, and manage documents in vector database
- **Semantic Search**: Retrieve relevant documents based on query similarity
- **AI Response Generation**: Generate contextual responses using language models
- **RESTful API**: Easy-to-use HTTP endpoints for all operations
- **Batch Processing**: Support for adding multiple documents at once
- **Database Statistics**: Monitor vector database state and performance

## Technical Stack

| Component | Technology |
|-----------|------------|
| **Framework** | FastAPI |
| **Vector Database** | Chroma DB |
| **LLM Orchestration** | Ollama |
| **Embedding Model** | Llama 3.5 (via Ollama) |
| **Language Model** | Llama 3.7+ (via Ollama) |
| **Runtime** | Python 3.9+ |

## Architecture

```
User Query
    ↓
[FastAPI Server]
    ├─→ [Vector DB Search] (Chroma) → Retrieve similar documents
    └─→ [RAG Pipeline]
        ├─→ [Context Building]
        └─→ [LLM Response] (Ollama) → Generate response based on context
            ↓
        Response Output
```

## Installation

### Prerequisites
- Python 3.9 or higher
- Ollama installed and running ([Download Ollama](https://ollama.ai))
- pip package manager

### Setup Steps

1. **Clone and Setup Environment**
   ```bash
   cd RAC_Application
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Ollama Models** (if not already available)
   ```bash
   # Ensure Ollama is running
   ollama pull llama2
   ```

4. **Create Environment Configuration** (optional)
   ```bash
   # Create .env file with custom settings
   cp .env.example .env
   ```

5. **Start the Application**
   ```bash
   python main.py
   ```
   
   The API will be available at `http://localhost:8000`

## Configuration

### Environment Variables
Create a `.env` file to customize settings:

```env
# API Settings
APP_NAME=RAC Application
APP_VERSION=1.0.0
DEBUG=false

# Ollama Settings
OLLAMA_BASE_URL=http://localhost:11434
EMBEDDING_MODEL=llama2-embed
LANGUAGE_MODEL=llama2

# Vector Database Settings
# For local Chroma: leave these commented out
# For remote Chroma:
# CHROMA_HOST=localhost
# CHROMA_PORT=8000

CHROMA_COLLECTION_NAME=rac_documents

# RAG Settings
TOP_K_DOCUMENTS=5
TEMPERATURE=0.7
MAX_TOKENS=512
```

## API Endpoints

### Health Check
- **GET** `/health` - Check application health status

### Query Processing
- **POST** `/query` - Process a user query through RAG pipeline
  ```json
  {
    "query": "What is machine learning?",
    "top_k": 5
  }
  ```

### Document Management
- **POST** `/documents/add` - Add a single document
  ```json
  {
    "text": "Document content here",
    "metadata": {"source": "book", "author": "John"}
  }
  ```

- **POST** `/documents/add-batch` - Add multiple documents
  ```json
  {
    "documents": ["Doc1 content", "Doc2 content"],
    "metadatas": [{"id": 1}, {"id": 2}]
  }
  ```

- **GET** `/documents/stats` - Get database statistics

- **DELETE** `/documents/clear` - Clear all documents

## Usage Examples

### Using Python Requests
```python
import requests

BASE_URL = "http://localhost:8000"

# Add a document
doc_response = requests.post(
    f"{BASE_URL}/documents/add",
    json={
        "text": "Python is a powerful programming language",
        "metadata": {"topic": "programming"}
    }
)
print(doc_response.json())

# Query the RAG pipeline
query_response = requests.post(
    f"{BASE_URL}/query",
    json={"query": "What is Python?"}
)
result = query_response.json()
print(f"Response: {result['generated_response']}")
```

### Using cURL
```bash
# Add document
curl -X POST "http://localhost:8000/documents/add" \
  -H "Content-Type: application/json" \
  -d '{"text": "Python is powerful", "metadata": {}}'

# Query
curl -X POST "http://localhost:8000/query" \
  -H "Content-Type: application/json" \
  -d '{"query": "What is Python?"}'
```

## Project Structure

```
RAC_Application/
├── main.py                 # FastAPI application server
├── config.py              # Configuration settings
├── rag_pipeline.py        # RAG pipeline implementation
├── vector_db.py           # Vector database integration
├── requirements.txt       # Python dependencies
├── .gitignore            # Git ignore file
├── .env.example          # Example environment variables
└── README.md             # This file
```

## Development

### Running in Debug Mode
```bash
# Set debug flag in .env
DEBUG=true

# Run with auto-reload
python main.py
```

### Testing Endpoints
Use the interactive API documentation:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

### Adding Custom Middleware
Modify the CORS settings in `main.py` to restrict origins as needed.

## Troubleshooting

### Ollama Connection Issues
```
Error: Failed to connect to Ollama
```
- Ensure Ollama is running: `ollama serve`
- Check OLLAMA_BASE_URL in configuration
- Verify port 11434 is accessible

### Chroma DB Issues
```
Error: Failed to initialize Chroma DB
```
- Check `chroma_data/` directory permissions
- Clear data and reinitialize: `rm -rf chroma_data/`

### Out of Memory
- Reduce `MAX_TOKENS` in configuration
- Use smaller Ollama models
- Reduce `TOP_K_DOCUMENTS` to retrieve fewer documents

## Submission Requirements

When submitting this project:
1. Ensure all source code is in a GitHub repository
2. Update this README.md with:
   - Your team member names
   - Any customizations made
   - Additional features implemented
3. Include setup and usage instructions
4. Group submissions can be made (max 4 people), but each member contributes individually

## Performance Optimization

- **Embedding Generation**: Reuse embeddings for repeated queries
- **Document Retrieval**: Adjust `top_k` based on document collection size
- **Model Selection**: Use smaller models for faster inference
- **Batch Processing**: Use batch endpoints for document ingestion

## Future Enhancements

- [ ] Advanced filtering and metadata search
- [ ] Document indexing optimization
- [ ] Multi-language support
- [ ] Streaming responses
- [ ] Authentication and authorization
- [ ] Caching layer for frequent queries
- [ ] Document versioning
- [ ] Custom prompt templates

## License

This project is part of an educational RAG implementation exercise.

## Support

For issues or questions, please refer to the documentation or contact the development team.

---

**Last Updated**: May 2026  
**Version**: 1.0.0
