# YouTube Content Analysis Platform

## Project Vision

This platform provides an intelligent system for analyzing YouTube content through a combination of video processing, knowledge graph construction, and AI-powered querying. The system enables users to extract structured insights from YouTube videos using advanced OCR, natural language processing, and graph-based retrieval augmented generation (GraphRAG).

### Core Capabilities

- **Automated Content Extraction**: Download and process YouTube videos with metadata
- **Intelligent OCR Processing**: Extract text from video frames using PaddleOCR
- **Knowledge Graph Construction**: Build semantic relationships from extracted content using Neo4j
- **Vector-Based Retrieval**: Enable similarity search across content using Chroma vector store
- **AI-Powered Analysis**: Query and analyze content using local LLMs via Ollama
- **Interactive Interface**: User-friendly Streamlit frontend for exploration and visualization

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend (Streamlit)                     │
│              User Interface & Visualization                  │
└────────────────────────┬────────────────────────────────────┘
                         │
                         │ REST API
                         │
┌────────────────────────▼────────────────────────────────────┐
│                    Backend Service                           │
│          API Gateway, Business Logic, Orchestration          │
└──┬──────────┬────────────────┬──────────────┬───────────────┘
   │          │                │              │
   │          │                │              │
┌──▼─────┐ ┌─▼─────────┐  ┌──▼──────────┐ ┌─▼──────────────┐
│ Youtu- │ │  Ollama   │  │   Neo4j     │ │    Chroma      │
│ Agent  │ │  (LLM)    │  │ (Knowledge  │ │ (Vector Store) │
│        │ │           │  │   Graph)    │ │                │
└──┬─────┘ └───────────┘  └─────────────┘ └────────────────┘
   │
   │ Video Processing
   │
┌──▼─────────────┐
│  PaddleOCR     │
│ Text Extraction│
└────────────────┘
```

### Component Responsibilities

- **Frontend**: Streamlit-based UI for user interactions, query submission, and result visualization
- **Backend Service**: FastAPI/Flask service handling API requests, workflow orchestration, and data management
- **Youtu-Agent**: Custom service for YouTube video download, frame extraction, and preprocessing
- **Ollama**: Local LLM inference server for natural language understanding and generation
- **Neo4j**: Graph database storing relationships between entities, topics, and content
- **Chroma**: Vector database for semantic search and retrieval
- **PaddleOCR**: Optical character recognition engine for extracting text from video frames

## Technology Stack

### Backend Services
- **Python 3.10+**: Core language for all backend services
- **FastAPI**: Modern, high-performance web framework for backend API
- **Poetry/pip**: Dependency management

### AI & ML
- **Ollama**: Local LLM inference (Llama 2, Mistral, etc.)
- **PaddleOCR**: Multi-language OCR capability
- **LangChain**: LLM application framework for RAG pipelines
- **Sentence Transformers**: Text embedding generation

### Data Storage
- **Neo4j**: Graph database for knowledge representation
- **Chroma**: Vector store for embeddings
- **SQLite/PostgreSQL**: Relational data storage

### Frontend
- **Streamlit**: Interactive web application framework
- **Plotly/Matplotlib**: Data visualization

### Infrastructure & DevOps
- **Docker & Docker Compose**: Containerization and local orchestration
- **Kubernetes** (future): Production deployment orchestration
- **Terraform**: Infrastructure as Code
- **GitHub Actions**: CI/CD pipelines

### Video Processing
- **yt-dlp**: YouTube video download
- **FFmpeg**: Video frame extraction and processing
- **OpenCV**: Computer vision operations

## Deployment Targets

### Phase 1: Local Development
- Docker Compose for local service orchestration
- Minimal resource requirements for developer machines
- Hot-reload capabilities for rapid iteration

### Phase 2: Single Server Deployment
- Docker Swarm or single-node Kubernetes
- Suitable for small teams or proof-of-concept demonstrations
- 16GB+ RAM, 4+ CPU cores recommended

### Phase 3: Production Cloud Deployment
- Multi-node Kubernetes cluster
- Cloud provider: AWS, GCP, or Azure
- Horizontal scaling for backend services
- Managed database services option
- CDN integration for static assets
- Monitoring and observability stack (Prometheus, Grafana)

## Phase Roadmap

### Phase 1: Foundation (Current)
**Goals**: Establish repository structure, core architecture, and basic service scaffolding

**Deliverables**:
- ✅ Repository structure with organized folders
- ✅ Comprehensive documentation
- ⬜ Docker Compose setup for all services
- ⬜ Basic Youtu-Agent implementation (video download)
- ⬜ PaddleOCR integration and testing
- ⬜ Neo4j and Chroma database initialization
- ⬜ Ollama service setup with basic model

### Phase 2: Core Pipeline (Weeks 2-4)
**Goals**: Build end-to-end content processing pipeline

**Deliverables**:
- ⬜ Video download and frame extraction workflow
- ⬜ OCR processing pipeline
- ⬜ Knowledge graph construction logic
- ⬜ Vector embedding generation and storage
- ⬜ Basic backend API endpoints
- ⬜ Unit tests for core components

### Phase 3: RAG & Query System (Weeks 5-7)
**Goals**: Implement intelligent querying and retrieval

**Deliverables**:
- ⬜ GraphRAG implementation for hybrid retrieval
- ⬜ LLM integration for natural language queries
- ⬜ Context-aware response generation
- ⬜ Query optimization and caching
- ⬜ Integration tests for RAG pipeline

### Phase 4: Frontend & UX (Weeks 8-10)
**Goals**: Build user-facing interface and visualization

**Deliverables**:
- ⬜ Streamlit dashboard implementation
- ⬜ Video upload/URL submission interface
- ⬜ Query interface with natural language support
- ⬜ Knowledge graph visualization
- ⬜ Results presentation and export features
- ⬜ User authentication (optional)

### Phase 5: Optimization & Production Ready (Weeks 11-12)
**Goals**: Performance tuning and production hardening

**Deliverables**:
- ⬜ Performance benchmarking and optimization
- ⬜ Error handling and retry mechanisms
- ⬜ Comprehensive logging and monitoring
- ⬜ Production deployment configuration
- ⬜ Documentation and user guides
- ⬜ Security audit and hardening

### Future Enhancements
- Multi-user support with workspace isolation
- Real-time video stream processing
- Multi-modal analysis (audio transcription + visual)
- Custom model fine-tuning capability
- API for third-party integrations
- Advanced analytics and reporting

## Getting Started

### Prerequisites
- Docker 20.10+ and Docker Compose 2.0+
- Git
- 16GB RAM minimum (recommended for running all services locally)
- 50GB+ free disk space

### Quick Start

```bash
# Clone the repository
git clone <repository-url>
cd <repository-name>

# Start all services with Docker Compose
docker-compose up -d

# Access the frontend
open http://localhost:8501

# Access backend API documentation
open http://localhost:8000/docs
```

### Development Setup

```bash
# Backend service setup
cd services/backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py

# Agent service setup
cd services/agent
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python agent.py

# Frontend setup
cd frontend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=services --cov-report=html

# Run specific test suite
pytest services/backend/tests/
```

## Project Structure

See [docs/structure.md](docs/structure.md) for detailed information about the codebase organization and component interactions.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## Coding Standards

Refer to [CODING_STANDARDS.md](CODING_STANDARDS.md) for style guides, naming conventions, and best practices.

## License

[To be determined]

## Contact & Support

[To be added]
