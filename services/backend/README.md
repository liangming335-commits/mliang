# Backend Service

The main backend API service that orchestrates workflows, implements GraphRAG, and provides REST API endpoints for the frontend.

## Features

- RESTful API for video management and querying
- GraphRAG implementation for hybrid retrieval
- Integration with Neo4j (knowledge graph)
- Integration with Chroma (vector store)
- Integration with Ollama (LLM inference)
- Workflow orchestration across services
- Authentication and authorization (planned)

## Technology Stack

- Python 3.10+
- FastAPI
- SQLAlchemy (ORM)
- LangChain (RAG framework)
- Neo4j Python Driver
- Chroma Client
- Pydantic (validation)
- Alembic (migrations)

## Setup

### Prerequisites

- Python 3.10+
- Neo4j database running
- Chroma vector store running
- Ollama server running
- Youtu-Agent service running

### Installation

```bash
cd services/backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Configuration

Create a `.env` file:

```
# Server
BACKEND_HOST=0.0.0.0
BACKEND_PORT=8000
LOG_LEVEL=INFO

# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/youtube_analysis
# or for SQLite: DATABASE_URL=sqlite:///./data.db

# Neo4j
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=password

# Chroma
CHROMA_HOST=localhost
CHROMA_PORT=8002
CHROMA_PERSIST_DIR=/path/to/chroma_data

# Ollama
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=llama2
OLLAMA_EMBEDDING_MODEL=all-MiniLM-L6-v2

# Youtu-Agent
AGENT_URL=http://localhost:8001

# RAG Configuration
MAX_CONTEXT_LENGTH=4096
TOP_K_VECTOR=10
GRAPH_HOP_DISTANCE=2
TEMPERATURE=0.7
```

## Running

### Development

```bash
python src/main.py
```

Or with auto-reload:

```bash
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000
```

### Production

```bash
uvicorn src.main:app --host 0.0.0.0 --port 8000 --workers 4
```

### Docker

```bash
docker build -t backend -f ../../infra/docker/backend.Dockerfile .
docker run -p 8000:8000 backend
```

## API Documentation

Once running, visit:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## API Endpoints

### Video Management

```
POST   /api/v1/videos              # Submit video for processing
GET    /api/v1/videos              # List all videos
GET    /api/v1/videos/{id}         # Get video details
DELETE /api/v1/videos/{id}         # Delete video
GET    /api/v1/videos/{id}/status  # Get processing status
```

### Query & Analysis

```
POST   /api/v1/query               # Submit natural language query
GET    /api/v1/query/{id}          # Get query results
POST   /api/v1/analyze             # Analyze specific content
```

### Knowledge Graph

```
GET    /api/v1/graph/nodes         # Get graph nodes
GET    /api/v1/graph/relationships # Get relationships
POST   /api/v1/graph/query         # Execute Cypher query
GET    /api/v1/graph/visualize     # Get visualization data
```

### System

```
GET    /health                     # Health check
GET    /health/ready               # Readiness check
GET    /metrics                    # Prometheus metrics
```

## Project Structure

```
services/backend/
├── src/
│   ├── main.py                  # FastAPI application
│   ├── config.py                # Configuration
│   ├── models/                  # Pydantic models
│   │   ├── video.py
│   │   ├── query.py
│   │   └── graph.py
│   ├── db/                      # Database modules
│   │   ├── models.py            # SQLAlchemy models
│   │   ├── database.py          # Database connection
│   │   ├── neo4j_manager.py     # Neo4j operations
│   │   └── chroma_manager.py    # Chroma operations
│   ├── services/                # Business logic
│   │   ├── orchestrator.py      # Workflow orchestration
│   │   ├── rag_engine.py        # GraphRAG implementation
│   │   ├── llm_service.py       # Ollama integration
│   │   ├── entity_extractor.py  # Entity extraction
│   │   └── graph_builder.py     # Knowledge graph construction
│   ├── api/                     # API routes
│   │   ├── v1/
│   │   │   ├── videos.py
│   │   │   ├── query.py
│   │   │   └── graph.py
│   │   └── dependencies.py      # Dependency injection
│   └── utils/                   # Utilities
│       ├── logger.py
│       ├── embeddings.py
│       └── text_processing.py
├── migrations/                  # Alembic migrations
├── tests/                       # Tests
│   ├── test_rag_engine.py
│   ├── test_graph_builder.py
│   └── test_api/
├── requirements.txt
└── README.md
```

## GraphRAG Implementation

The backend implements a hybrid retrieval system:

### 1. Vector Retrieval (Chroma)
- Convert query to embedding
- Search for semantically similar content
- Return top-K results with metadata

### 2. Graph Retrieval (Neo4j)
- Extract entities from query
- Traverse knowledge graph
- Find related entities and relationships
- Expand context using graph structure

### 3. Context Fusion
- Merge vector and graph results
- Deduplicate information
- Rank by relevance
- Limit to LLM context window

### 4. Response Generation
- Assemble context with sources
- Format prompt for LLM
- Generate response via Ollama
- Post-process and validate

## Database Migrations

```bash
# Create a new migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1
```

## Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test suite
pytest tests/test_rag_engine.py

# Run integration tests
pytest tests/integration/
```

## Development

### Environment Setup

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Setup pre-commit hooks
pre-commit install
```

### Code Quality

```bash
# Format code
black src/

# Lint
flake8 src/
pylint src/

# Type checking
mypy src/
```

## Monitoring

### Logging
- Structured JSON logs
- Correlation IDs for request tracing
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL

### Metrics
Prometheus metrics exposed at `/metrics`:
- Request duration
- Request count
- Error rate
- Database query time
- LLM inference time

### Health Checks
- `/health`: Basic liveness check
- `/health/ready`: Checks all dependencies

## Performance Optimization

### Caching
- Query result caching (Redis)
- Embedding caching
- Database connection pooling

### Async Operations
- Async database queries
- Concurrent API calls to external services
- Background task processing

### Rate Limiting
- Per-user rate limits
- Per-endpoint rate limits
- Token bucket algorithm

## Security

### Authentication
- JWT-based authentication (planned)
- API key authentication for service-to-service

### Authorization
- Role-based access control (planned)
- Resource-level permissions

### Input Validation
- Pydantic models for all inputs
- SQL injection prevention (parameterized queries)
- XSS protection

## Troubleshooting

### Cannot connect to Neo4j
```bash
# Check Neo4j is running
docker ps | grep neo4j

# Test connection
python -c "from neo4j import GraphDatabase; driver = GraphDatabase.driver('bolt://localhost:7687', auth=('neo4j', 'password')); driver.verify_connectivity()"
```

### Cannot connect to Ollama
```bash
# Check Ollama is running
curl http://localhost:11434/api/version

# List available models
ollama list
```

### Slow query performance
- Check database indexes
- Monitor slow query logs
- Profile RAG pipeline
- Consider caching frequent queries

## Future Enhancements

- [ ] Task queue (Celery) for long-running operations
- [ ] WebSocket support for real-time updates
- [ ] Batch processing endpoints
- [ ] Advanced analytics endpoints
- [ ] Export functionality (PDF, JSON, CSV)
- [ ] Multi-user workspace support
- [ ] Audit logging

## Contributing

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for guidelines.

## License

[To be determined]
