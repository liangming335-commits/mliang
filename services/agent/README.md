# Youtu-Agent Service

The Youtu-Agent service handles YouTube video acquisition, frame extraction, and OCR processing.

## Features

- Download YouTube videos using yt-dlp
- Extract frames at specified intervals using FFmpeg
- Integrate with PaddleOCR for text extraction
- Manage video file storage and cleanup
- RESTful API for video processing operations

## Technology Stack

- Python 3.10+
- FastAPI
- yt-dlp
- FFmpeg
- OpenCV
- PaddleOCR

## Setup

### Prerequisites

- Python 3.10+
- FFmpeg installed
- PaddleOCR models (downloaded on first run)

### Installation

```bash
cd services/agent
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Configuration

Create a `.env` file:

```
AGENT_HOST=0.0.0.0
AGENT_PORT=8001
DATA_DIR=/path/to/data
VIDEO_QUALITY=720p
FRAME_INTERVAL=1
MAX_VIDEO_SIZE=1073741824  # 1GB in bytes
PADDLEOCR_LANG=en
LOG_LEVEL=INFO
```

## Running

### Development

```bash
python src/main.py
```

### Production

```bash
uvicorn src.main:app --host 0.0.0.0 --port 8001 --workers 4
```

### Docker

```bash
docker build -t youtu-agent -f ../../infra/docker/agent.Dockerfile .
docker run -p 8001:8001 -v $(pwd)/../../data:/app/data youtu-agent
```

## API Endpoints

### Download Video

```
POST /api/v1/videos/download
Content-Type: application/json

{
  "url": "https://youtube.com/watch?v=...",
  "quality": "720p"
}
```

### Extract Frames

```
POST /api/v1/videos/{video_id}/extract
Content-Type: application/json

{
  "interval": 1.0,
  "max_frames": 100
}
```

### Get Status

```
GET /api/v1/videos/{video_id}/status
```

### Delete Video

```
DELETE /api/v1/videos/{video_id}
```

## Project Structure

```
services/agent/
├── src/
│   ├── main.py              # FastAPI application entry point
│   ├── config.py            # Configuration management
│   ├── models/              # Pydantic models
│   │   ├── video.py
│   │   └── ocr.py
│   ├── services/            # Business logic
│   │   ├── downloader.py    # Video download service
│   │   ├── extractor.py     # Frame extraction service
│   │   └── ocr_service.py   # OCR processing service
│   ├── api/                 # API routes
│   │   └── routes.py
│   └── utils/               # Utilities
│       ├── file_manager.py
│       └── logger.py
├── tests/                   # Unit and integration tests
│   ├── test_downloader.py
│   ├── test_extractor.py
│   └── test_ocr_service.py
├── requirements.txt
├── Dockerfile
└── README.md
```

## Testing

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# Run specific test
pytest tests/test_downloader.py
```

## Development

### Adding New Features

1. Create feature branch
2. Implement changes in appropriate modules
3. Add tests
4. Update API documentation
5. Submit pull request

### Code Style

- Follow PEP 8
- Use type hints
- Add docstrings to all public functions
- Keep functions small and focused

## Troubleshooting

### FFmpeg not found

Install FFmpeg:
```bash
# Ubuntu/Debian
sudo apt-get install ffmpeg

# macOS
brew install ffmpeg

# Windows
# Download from https://ffmpeg.org/download.html
```

### PaddleOCR model download fails

Models are downloaded on first use. If download fails:
1. Check internet connection
2. Manually download models from PaddleOCR GitHub
3. Place in `~/.paddleocr/` directory

### Video download fails

- Verify YouTube URL is valid
- Check for regional restrictions
- Update yt-dlp: `pip install -U yt-dlp`

## Performance Considerations

- Frame extraction can be CPU-intensive
- OCR processing can be GPU-accelerated if CUDA available
- Consider implementing task queue for long-running operations
- Use caching for frequently accessed videos

## Future Enhancements

- [ ] Support for playlist processing
- [ ] Parallel frame extraction
- [ ] GPU acceleration for OCR
- [ ] Streaming video support
- [ ] Audio transcription integration
- [ ] Progress tracking for long videos

## Contributing

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for guidelines.

## License

[To be determined]
