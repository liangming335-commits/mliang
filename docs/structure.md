# Project Structure and Component Interactions

This document provides a detailed overview of the codebase organization and explains how the various components interact to deliver the YouTube content analysis platform.

## Directory Structure

```
.
├── docs/                       # Documentation
│   ├── structure.md           # This file
│   ├── api.md                 # API documentation (future)
│   ├── architecture.md        # Detailed architecture (future)
│   └── deployment.md          # Deployment guides (future)
│
├── infra/                     # Infrastructure as Code
│   ├── docker/                # Dockerfiles for services
│   │   ├── agent.Dockerfile
│   │   ├── backend.Dockerfile
│   │   └── frontend.Dockerfile
│   ├── kubernetes/            # K8s manifests
│   │   ├── deployments/
│   │   ├── services/
│   │   └── configmaps/
│   └── terraform/             # Terraform configurations
│       ├── aws/
│       ├── gcp/
│       └── modules/
│
├── services/                  # Backend microservices
│   ├── agent/                # Youtu-Agent service
│   │   ├── src/
│   │   ├── tests/
│   │   ├── requirements.txt
│   │   └── README.md
│   │
│   └── backend/              # Main backend API service
│       ├── src/
│       ├── tests/
│       ├── requirements.txt
│       └── README.md
│
├── frontend/                  # Streamlit frontend application
│   ├── pages/                # Multi-page app structure
│   ├── components/           # Reusable UI components
│   ├── utils/                # Frontend utilities
│   ├── app.py                # Main Streamlit app
│   ├── requirements.txt
│   └── README.md
│
├── data/                      # Data storage (gitignored)
│   ├── raw/                  # Raw downloaded videos
│   ├── processed/            # Processed frames and extractions
│   ├── models/               # ML model weights
│   └── exports/              # Exported results
│
├── docker-compose.yml         # Local development orchestration
├── .gitignore
├── README.md
├── CONTRIBUTING.md
└── CODING_STANDARDS.md
```

## Component Architecture

### Overview Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         User Interface                           │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │               Streamlit Frontend                           │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │  │
│  │  │  Video   │  │  Query   │  │  Graph   │  │ Results  │ │  │
│  │  │  Upload  │  │Interface │  │   Viz    │  │  View    │ │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────┬───────────────────────────────────────┘
                          │ HTTP/REST API
┌─────────────────────────▼───────────────────────────────────────┐
│                    Backend Service (FastAPI)                     │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Request    │  │  Workflow    │  │  Response    │          │
│  │   Handler    │→ │ Orchestrator │→ │  Formatter   │          │
│  └──────────────┘  └──────┬───────┘  └──────────────┘          │
│                            │                                      │
│  ┌─────────────────────────┼─────────────────────────┐          │
│  │         Query Processor & RAG Engine              │          │
│  │  ┌──────────┐  ┌──────────┐  ┌─────────────┐    │          │
│  │  │ Context  │→ │  Hybrid  │→ │  Response   │    │          │
│  │  │Retrieval │  │ Retrieval│  │ Generation  │    │          │
│  │  └──────────┘  └──────────┘  └─────────────┘    │          │
│  └───────────────────────────────────────────────────┘          │
└──┬────────────┬────────────────┬────────────┬────────────────┬──┘
   │            │                │            │                │
   │ RPC/API    │ gRPC/REST     │ API        │ API           │ API
   │            │                │            │                │
┌──▼──────┐  ┌─▼────────┐   ┌──▼────────┐ ┌─▼──────────┐  ┌─▼─────┐
│ Youtu-  │  │  Ollama  │   │   Neo4j   │ │   Chroma   │  │PaddleO│
│ Agent   │  │   LLM    │   │  (Graph   │ │  (Vector   │  │  CR   │
│         │  │  Server  │   │    DB)    │ │   Store)   │  │Engine │
└────┬────┘  └──────────┘   └───────────┘ └────────────┘  └───────┘
     │
     │ Video Processing Pipeline
     │
┌────▼──────────────────────────────────────┐
│  ┌─────────┐  ┌─────────┐  ┌──────────┐  │
│  │Download │→ │ Extract │→ │   OCR    │  │
│  │ (yt-dlp)│  │ Frames  │  │Processing│  │
│  │         │  │(FFmpeg) │  │          │  │
│  └─────────┘  └─────────┘  └──────────┘  │
└───────────────────────────────────────────┘
```

## Component Details

### 1. Youtu-Agent Service

**Purpose**: Handles YouTube video acquisition and preprocessing

**Responsibilities**:
- Download YouTube videos using `yt-dlp`
- Extract frames at specified intervals using FFmpeg
- Perform initial video analysis (duration, resolution, format)
- Manage video file storage and cleanup
- Coordinate with PaddleOCR for text extraction

**Technology Stack**:
- Python 3.10+
- yt-dlp (YouTube download)
- FFmpeg (video processing)
- OpenCV (frame manipulation)
- FastAPI (API endpoints)

**Key Operations**:
1. **Video Download**: 
   - Input: YouTube URL, quality preference
   - Process: Download video with metadata
   - Output: Video file path, metadata JSON

2. **Frame Extraction**:
   - Input: Video file path, interval (seconds)
   - Process: Extract frames using FFmpeg
   - Output: Array of frame image files

3. **OCR Processing**:
   - Input: Frame images
   - Process: Call PaddleOCR engine for text extraction
   - Output: Text data with bounding boxes and confidence scores

**API Endpoints**:
```
POST   /api/v1/videos/download      # Download YouTube video
POST   /api/v1/videos/{id}/extract  # Extract frames
GET    /api/v1/videos/{id}/status   # Get processing status
DELETE /api/v1/videos/{id}          # Delete video and artifacts
```

**Interaction with Other Components**:
- **PaddleOCR**: Direct integration for OCR processing
- **Backend Service**: Receives job requests, reports status
- **File System**: Stores videos and extracted frames in `data/`

### 2. Backend Service

**Purpose**: Core API gateway and business logic orchestration

**Responsibilities**:
- Expose REST API for frontend consumption
- Orchestrate workflows across services
- Implement GraphRAG retrieval logic
- Manage application state and job queues
- Handle authentication and authorization (future)

**Technology Stack**:
- Python 3.10+
- FastAPI (web framework)
- SQLAlchemy (ORM for metadata)
- Celery (task queue - future)
- Pydantic (data validation)
- LangChain (RAG framework)

**Core Modules**:

1. **API Layer** (`api/routes.py`):
   - RESTful endpoints
   - Request validation
   - Response formatting
   - Error handling

2. **Workflow Orchestrator** (`services/orchestrator.py`):
   - Coordinate video processing pipeline
   - Manage job lifecycle
   - Handle failures and retries

3. **RAG Engine** (`services/rag_engine.py`):
   - Implement GraphRAG algorithm
   - Hybrid retrieval (vector + graph)
   - Context assembly for LLM
   - Response generation

4. **Database Managers**:
   - Neo4j Manager (`db/neo4j_manager.py`): Graph operations
   - Chroma Manager (`db/chroma_manager.py`): Vector operations
   - Metadata DB (`db/models.py`): Relational metadata

**API Endpoints**:
```
# Video Management
POST   /api/v1/videos              # Submit new video for processing
GET    /api/v1/videos              # List all videos
GET    /api/v1/videos/{id}         # Get video details
DELETE /api/v1/videos/{id}         # Delete video

# Query & Analysis
POST   /api/v1/query               # Submit natural language query
GET    /api/v1/query/{id}          # Get query results
POST   /api/v1/analyze             # Analyze specific content

# Knowledge Graph
GET    /api/v1/graph/nodes         # Get graph nodes
GET    /api/v1/graph/relationships # Get relationships
POST   /api/v1/graph/query         # Cypher query interface
```

**Interaction with Other Components**:
- **Youtu-Agent**: Delegates video processing tasks
- **Ollama**: Sends prompts, receives LLM responses
- **Neo4j**: Stores/queries knowledge graph
- **Chroma**: Stores/queries vector embeddings
- **Frontend**: Serves API requests

### 3. GraphRAG Implementation

**Purpose**: Hybrid retrieval system combining vector search and graph traversal

**Algorithm Flow**:

```
User Query
    │
    ├─→ [Vector Search] → Chroma DB → Top-K similar chunks
    │                                        │
    │                                        ├─→ Extract entity IDs
    │                                        │
    ├─→ [Entity Extraction] → NER/LLM       │
    │                             │          │
    │                             └──────────┘
    │                                   │
    └─→ [Graph Traversal] ← Neo4j ← Entity IDs
              │
              ├─→ Find related entities (1-2 hops)
              ├─→ Aggregate relationships
              └─→ Retrieve connected documents
                        │
                        ├─→ [Context Assembly]
                        │      - Vector results
                        │      - Graph context
                        │      - Metadata
                        │
                        ├─→ [Prompt Engineering]
                        │      - Format context
                        │      - Add instructions
                        │
                        └─→ [LLM Generation] → Ollama → Final Answer
```

**Key Components**:

1. **Vector Retrieval** (Chroma):
   - Semantic similarity search
   - Return top-K most relevant chunks
   - Include metadata (video ID, timestamp, etc.)

2. **Graph Retrieval** (Neo4j):
   - Entity-centric traversal
   - Relationship-based context expansion
   - Temporal and hierarchical relationships

3. **Context Fusion**:
   - Combine vector and graph results
   - Deduplicate information
   - Rank by relevance score
   - Limit to LLM context window

### 4. Ollama (LLM Server)

**Purpose**: Local large language model inference

**Responsibilities**:
- Host open-source LLMs (Llama 2, Mistral, etc.)
- Provide inference API
- Generate embeddings for text
- Process natural language queries

**Models**:
- **Llama 2 7B/13B**: General-purpose reasoning
- **Mistral 7B**: Fast, high-quality responses
- **CodeLlama**: Code understanding (if needed)
- **Sentence Transformers**: Text embeddings

**API Usage**:
```python
# Text generation
response = ollama.generate(
    model="llama2",
    prompt=prompt,
    temperature=0.7,
    max_tokens=500
)

# Embeddings
embedding = ollama.embeddings(
    model="all-MiniLM-L6-v2",
    text=content
)
```

**Interaction with Other Components**:
- **Backend RAG Engine**: Receives prompts, returns completions
- **Embedding Generation**: Creates vectors for Chroma storage

### 5. Neo4j (Graph Database)

**Purpose**: Store and query knowledge graph of video content

**Schema Design**:

```cypher
// Node Types
(:Video {id, url, title, duration, uploadDate})
(:Topic {name, category})
(:Entity {name, type, confidence})
(:Concept {name, definition})
(:Frame {videoId, timestamp, frameNumber})
(:TextSegment {content, confidence, language})

// Relationship Types
(:Video)-[:CONTAINS_FRAME]->(:Frame)
(:Frame)-[:HAS_TEXT]->(:TextSegment)
(:TextSegment)-[:MENTIONS_ENTITY]->(:Entity)
(:Entity)-[:RELATES_TO]->(:Topic)
(:Topic)-[:SUBTOPIC_OF]->(:Topic)
(:Entity)-[:CO_OCCURS_WITH]->(:Entity)
(:Video)-[:DISCUSSES_TOPIC]->(:Topic)
(:Concept)-[:RELATED_TO]->(:Concept)
```

**Key Queries**:

1. **Find Related Content**:
```cypher
MATCH (v:Video)-[:DISCUSSES_TOPIC]->(t:Topic)
WHERE t.name = 'Machine Learning'
RETURN v.title, v.url
```

2. **Entity Co-occurrence**:
```cypher
MATCH (e1:Entity)-[:CO_OCCURS_WITH]-(e2:Entity)
WHERE e1.name = 'Neural Networks'
RETURN e2.name, count(*) as frequency
ORDER BY frequency DESC
LIMIT 10
```

3. **Contextual Expansion**:
```cypher
MATCH path = (e:Entity)-[*1..2]-(related)
WHERE e.name IN ['AI', 'Deep Learning']
RETURN path
```

**Interaction with Other Components**:
- **Backend**: Stores processed content, executes queries
- **RAG Engine**: Provides graph-based context retrieval

### 6. Chroma (Vector Store)

**Purpose**: Store and retrieve document embeddings for semantic search

**Collections**:
- `video_frames`: Frame-level embeddings
- `text_segments`: Individual text chunk embeddings
- `video_summaries`: Full video summary embeddings

**Document Structure**:
```python
{
    "id": "frame_123_seg_1",
    "embedding": [0.123, 0.456, ...],  # 384 or 768 dimensions
    "metadata": {
        "video_id": "abc123",
        "frame_number": 123,
        "timestamp": 45.5,
        "text": "Original text content",
        "confidence": 0.95,
        "language": "en"
    }
}
```

**Key Operations**:

1. **Store Embeddings**:
```python
collection.add(
    embeddings=embeddings,
    documents=texts,
    metadatas=metadata,
    ids=ids
)
```

2. **Semantic Search**:
```python
results = collection.query(
    query_embeddings=query_embedding,
    n_results=10,
    where={"video_id": "abc123"}
)
```

**Interaction with Other Components**:
- **Backend**: Stores embeddings from processed content
- **RAG Engine**: Executes similarity searches
- **Ollama**: Generates embeddings for storage

### 7. PaddleOCR Engine

**Purpose**: Extract text from video frames

**Capabilities**:
- Multi-language support (80+ languages)
- Text detection (bounding boxes)
- Text recognition (character sequences)
- High accuracy on various fonts and backgrounds

**Processing Pipeline**:
```
Image Frame
    │
    ├─→ [Detection] → Locate text regions → Bounding boxes
    │
    └─→ [Recognition] → OCR each region → Text + Confidence
            │
            └─→ [Post-processing]
                  - Filter low confidence
                  - Merge nearby regions
                  - Clean text
                  → Structured output
```

**Output Format**:
```python
{
    "frame_id": "video123_frame045",
    "detections": [
        {
            "bbox": [[10, 20], [100, 20], [100, 50], [10, 50]],
            "text": "Machine Learning",
            "confidence": 0.98,
            "language": "en"
        },
        ...
    ]
}
```

**Interaction with Other Components**:
- **Youtu-Agent**: Receives frame images, returns OCR results
- **Backend**: Processed text stored in Neo4j and Chroma

### 8. Streamlit Frontend

**Purpose**: Interactive web interface for users

**Page Structure**:
- **Home** (`app.py`): Overview and quick actions
- **Upload** (`pages/1_upload.py`): Submit videos for processing
- **Browse** (`pages/2_browse.py`): View processed videos
- **Query** (`pages/3_query.py`): Natural language Q&A interface
- **Graph Viz** (`pages/4_graph.py`): Visualize knowledge graph
- **Analytics** (`pages/5_analytics.py`): Statistics and insights

**Key Features**:

1. **Video Submission**:
   - URL input field
   - Quality selection
   - Processing options

2. **Query Interface**:
   - Natural language input
   - Context display
   - Source attribution
   - Confidence scores

3. **Graph Visualization**:
   - Interactive network graph
   - Node filtering
   - Relationship exploration

4. **Results Display**:
   - Formatted answers
   - Source video clips
   - Related content suggestions

**API Integration**:
```python
import requests

# Submit video
response = requests.post(
    "http://backend:8000/api/v1/videos",
    json={"url": video_url, "quality": "720p"}
)

# Query
response = requests.post(
    "http://backend:8000/api/v1/query",
    json={"query": user_question, "video_ids": selected_videos}
)
```

**Interaction with Other Components**:
- **Backend API**: All data operations via REST API
- **Neo4j** (optional): Direct visualization of graph

## Data Flow Examples

### Example 1: Video Processing Flow

```
1. User submits YouTube URL via Frontend
   └→ Frontend: POST /api/v1/videos {url, quality}

2. Backend receives request
   ├→ Create job record in metadata DB
   └→ Forward to Youtu-Agent: POST /agent/download

3. Youtu-Agent downloads video
   ├→ yt-dlp downloads video file
   ├→ FFmpeg extracts frames every 1 second
   └→ Return: {video_path, frame_paths[]}

4. Youtu-Agent processes frames
   ├→ Send frames to PaddleOCR
   ├→ Receive OCR results with text and bounding boxes
   └→ Return to Backend: {ocr_results[]}

5. Backend processes OCR results
   ├→ Generate embeddings via Ollama
   ├→ Store embeddings in Chroma
   ├→ Extract entities and topics
   ├→ Build knowledge graph in Neo4j
   └→ Update job status to "complete"

6. Frontend polls for status
   └→ Display completion notification
```

### Example 2: Query Processing Flow

```
1. User enters query: "What topics are discussed about neural networks?"
   └→ Frontend: POST /api/v1/query {query, filters}

2. Backend RAG Engine processes query
   ├→ Generate query embedding via Ollama
   │
   ├→ [Parallel Retrieval]
   │   ├→ Chroma: vector search for similar content
   │   │   └→ Returns top 10 text segments
   │   │
   │   └→ Neo4j: entity-based graph traversal
   │       ├→ Extract entities: ["neural networks"]
   │       └→ Find related topics and entities within 2 hops
   │
   ├→ Merge and rank results
   │   └→ Deduplicate, score by relevance
   │
   ├→ Assemble context
   │   ├→ Top 5 vector results
   │   ├→ Graph relationships
   │   └→ Metadata (video titles, timestamps)
   │
   └→ Generate response via Ollama
       ├→ Format prompt with context
       ├→ Send to Ollama: POST /generate
       └→ Receive structured answer

3. Backend formats response
   ├→ Answer text
   ├→ Source attributions with timestamps
   ├→ Confidence score
   └→ Related entities/topics

4. Frontend displays results
   ├→ Main answer
   ├→ Source video links
   ├→ Graph visualization of entities
   └→ "Ask follow-up" input
```

## Scalability Considerations

### Horizontal Scaling
- **Backend Service**: Stateless, can run multiple instances behind load balancer
- **Youtu-Agent**: Task queue (Celery) for distributed processing
- **Frontend**: Multiple Streamlit instances with sticky sessions

### Database Scaling
- **Neo4j**: Cluster mode with read replicas
- **Chroma**: Distributed deployment with sharding
- **Metadata DB**: PostgreSQL with read replicas

### Caching Strategy
- Redis for:
  - Frequent query results (TTL: 1 hour)
  - Video processing status
  - Session data
  - Rate limiting

### Asynchronous Processing
- Celery workers for:
  - Video downloads
  - Frame extraction
  - OCR processing
  - Embedding generation
  - Graph construction

## Monitoring and Observability

### Metrics to Track
- Video processing time (end-to-end)
- Query response time
- OCR accuracy rates
- LLM token usage
- Database query performance
- API error rates

### Logging
- Structured JSON logs
- Correlation IDs across services
- Log levels: DEBUG, INFO, WARNING, ERROR
- Centralized logging (ELK stack or similar)

### Health Checks
Each service exposes:
```
GET /health       # Basic liveness
GET /health/ready # Readiness (dependencies available)
GET /metrics      # Prometheus metrics
```

## Development Workflow

### Local Development
1. Start services: `docker-compose up -d`
2. Access services:
   - Frontend: http://localhost:8501
   - Backend API: http://localhost:8000
   - API Docs: http://localhost:8000/docs
   - Neo4j Browser: http://localhost:7474
3. Make changes, services auto-reload
4. Run tests: `pytest`

### Adding New Features
1. Update relevant service code
2. Add tests
3. Update API documentation
4. Update this structure.md if architecture changes
5. Submit PR following CONTRIBUTING.md

## Future Enhancements

### Planned Components
- **Audio Transcription Service**: Whisper integration
- **Batch Processing**: Handle playlists
- **Admin Dashboard**: System monitoring UI
- **API Gateway**: Kong or similar for rate limiting, auth
- **Message Queue**: RabbitMQ or Kafka for event-driven architecture

### Advanced Features
- Multi-user workspaces
- Custom model fine-tuning
- Real-time streaming analysis
- Multi-modal search (image + text)
- Export to various formats (PDF, JSON, CSV)

## Conclusion

This architecture provides a solid foundation for building a scalable, maintainable YouTube content analysis platform. The modular design allows for independent development and deployment of components, while the GraphRAG approach enables powerful hybrid retrieval combining the benefits of vector search and graph traversal.

For more detailed information about specific components, refer to the README files in each service directory.
