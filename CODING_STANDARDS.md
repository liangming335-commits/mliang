# Coding Standards

This document outlines the coding standards, style guidelines, and best practices for the project. Following these standards ensures code consistency, maintainability, and quality across the entire codebase.

## Table of Contents
- [General Principles](#general-principles)
- [Python Standards](#python-standards)
- [JavaScript/TypeScript Standards](#javascripttypescript-standards)
- [API Design](#api-design)
- [Database Guidelines](#database-guidelines)
- [Git Practices](#git-practices)
- [Security Guidelines](#security-guidelines)

## General Principles

### Code Quality
- **Write self-documenting code**: Use clear, descriptive names
- **Keep it simple**: Avoid unnecessary complexity
- **DRY (Don't Repeat Yourself)**: Extract common logic into reusable functions
- **SOLID principles**: Follow object-oriented design principles
- **Fail fast**: Validate inputs early and provide clear error messages

### Code Organization
- One class/major function per file (when appropriate)
- Group related functionality together
- Keep files under 500 lines when possible
- Use clear directory structure

### Documentation
- Document the "why", not just the "what"
- Keep documentation close to the code
- Update docs when changing functionality
- Include examples for complex features

## Python Standards

### Style Guide
We follow [PEP 8](https://pep8.org/) with some project-specific additions.

### Formatting
- **Line length**: Maximum 100 characters (not the PEP 8 default of 79)
- **Indentation**: 4 spaces (no tabs)
- **Quotes**: Double quotes for strings, single quotes for string literals in code
- **Imports**: Organized in three groups (standard library, third-party, local)

```python
# Standard library
import os
import sys
from typing import List, Dict, Optional

# Third-party
import numpy as np
from fastapi import FastAPI

# Local
from services.agent.core import VideoProcessor
from utils.logging import logger
```

### Naming Conventions

```python
# Classes: PascalCase
class VideoProcessor:
    pass

# Functions and variables: snake_case
def process_video_frames(video_path: str) -> List[str]:
    frame_count = 0
    return []

# Constants: UPPER_SNAKE_CASE
MAX_VIDEO_SIZE = 1024 * 1024 * 100  # 100 MB
API_TIMEOUT = 30

# Private attributes/methods: prefix with underscore
class MyClass:
    def __init__(self):
        self._internal_state = None
    
    def _private_method(self):
        pass
```

### Type Hints
Always use type hints for function signatures:

```python
from typing import List, Dict, Optional, Union

def extract_frames(
    video_path: str,
    interval: int = 1,
    max_frames: Optional[int] = None
) -> List[Dict[str, Union[str, int]]]:
    """Extract frames from video at specified interval."""
    pass
```

### Docstrings
Use Google-style docstrings:

```python
def complex_function(param1: str, param2: int) -> Dict[str, any]:
    """
    Brief description of function.
    
    Longer description if needed, explaining the purpose and behavior
    of the function in more detail.
    
    Args:
        param1: Description of param1
        param2: Description of param2
    
    Returns:
        Dictionary containing results with keys:
            - key1: Description of key1
            - key2: Description of key2
    
    Raises:
        ValueError: If param2 is negative
        NetworkError: If API call fails
    
    Example:
        >>> result = complex_function("test", 42)
        >>> print(result['key1'])
        'value1'
    """
    pass
```

### Error Handling

```python
# Be specific with exceptions
try:
    result = risky_operation()
except ValueError as e:
    logger.error(f"Invalid value: {e}")
    raise
except NetworkError as e:
    logger.error(f"Network error: {e}")
    # Handle or re-raise
    
# Use custom exceptions for domain-specific errors
class VideoProcessingError(Exception):
    """Raised when video processing fails."""
    pass

# Always clean up resources
with open(file_path, 'r') as f:
    data = f.read()
```

### Project Structure (Python)

```
services/agent/
├── __init__.py
├── main.py                 # Entry point
├── config.py              # Configuration
├── models/                # Data models
│   ├── __init__.py
│   └── video.py
├── services/              # Business logic
│   ├── __init__.py
│   ├── downloader.py
│   └── processor.py
├── api/                   # API routes
│   ├── __init__.py
│   └── routes.py
├── utils/                 # Utilities
│   ├── __init__.py
│   └── helpers.py
└── tests/                 # Tests
    ├── __init__.py
    ├── test_downloader.py
    └── test_processor.py
```

## JavaScript/TypeScript Standards

### Style Guide
- Follow [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- Use ESLint and Prettier for consistency

### Formatting
- **Line length**: Maximum 100 characters
- **Indentation**: 2 spaces
- **Semicolons**: Always use semicolons
- **Quotes**: Single quotes for strings

```javascript
// Good
const videoUrl = 'https://youtube.com/watch?v=...';
const MAX_RETRIES = 3;

// Function declarations
function processVideo(url) {
  return fetch(url)
    .then(response => response.json())
    .catch(error => console.error(error));
}

// Arrow functions for callbacks
const videos = urls.map(url => ({
  url,
  status: 'pending'
}));
```

### Naming Conventions

```javascript
// Variables and functions: camelCase
const videoProcessor = new VideoProcessor();
function processFrame(frame) { }

// Classes and Components: PascalCase
class VideoProcessor { }
const MyComponent = () => { };

// Constants: UPPER_SNAKE_CASE
const MAX_FILE_SIZE = 1024 * 1024;
const API_ENDPOINT = '/api/v1';

// Private (by convention): prefix with underscore
class MyClass {
  _internalMethod() { }
}
```

## API Design

### REST API Conventions

```
GET    /api/v1/videos          # List videos
GET    /api/v1/videos/{id}     # Get specific video
POST   /api/v1/videos          # Create video processing job
PUT    /api/v1/videos/{id}     # Update video
DELETE /api/v1/videos/{id}     # Delete video
POST   /api/v1/videos/{id}/process  # Action on resource
```

### Request/Response Format

```json
// Success Response
{
  "success": true,
  "data": {
    "id": "123",
    "title": "Video Title",
    "status": "processing"
  },
  "metadata": {
    "timestamp": "2024-01-01T12:00:00Z",
    "version": "1.0"
  }
}

// Error Response
{
  "success": false,
  "error": {
    "code": "VIDEO_NOT_FOUND",
    "message": "Video with ID 123 not found",
    "details": {
      "video_id": "123"
    }
  },
  "metadata": {
    "timestamp": "2024-01-01T12:00:00Z",
    "version": "1.0"
  }
}
```

### Status Codes
- `200 OK`: Successful GET, PUT, PATCH
- `201 Created`: Successful POST
- `204 No Content`: Successful DELETE
- `400 Bad Request`: Invalid input
- `401 Unauthorized`: Authentication required
- `403 Forbidden`: Authenticated but not authorized
- `404 Not Found`: Resource not found
- `422 Unprocessable Entity`: Validation errors
- `500 Internal Server Error`: Server error

## Database Guidelines

### Neo4j (Graph Database)

```cypher
// Node labels: PascalCase
CREATE (v:Video {id: '123', title: 'Title'})
CREATE (t:Topic {name: 'AI'})

// Relationship types: UPPER_SNAKE_CASE
CREATE (v)-[:CONTAINS_TOPIC]->(t)

// Property names: camelCase
{
  videoId: '123',
  createdAt: timestamp(),
  processingStatus: 'complete'
}
```

### SQL Conventions

```sql
-- Table names: snake_case, plural
CREATE TABLE video_metadata (
    id SERIAL PRIMARY KEY,
    video_id VARCHAR(255) NOT NULL,
    title TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Column names: snake_case
-- Index names: idx_tablename_columnname
CREATE INDEX idx_video_metadata_video_id ON video_metadata(video_id);
```

### Migration Files
- Use timestamps in migration filenames: `20240101_120000_create_videos_table.sql`
- Include both up and down migrations
- Keep migrations small and focused

## Git Practices

### Commit Messages
Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(agent): add YouTube video download capability
fix(backend): resolve CORS issue for API endpoints
docs(readme): update setup instructions
refactor(ocr): simplify text extraction pipeline
test(agent): add tests for frame extraction
chore(deps): update dependencies to latest versions
```

### Branch Strategy
- `main`: Production-ready code
- `develop`: Integration branch for features
- `feature/*`: New features
- `fix/*`: Bug fixes
- `hotfix/*`: Urgent production fixes

### Pull Requests
- Keep PRs small and focused (< 400 lines when possible)
- Write descriptive PR titles and descriptions
- Link related issues
- Request reviews from appropriate team members
- Ensure CI passes before requesting review

## Security Guidelines

### Secrets Management
- Never commit secrets, API keys, or passwords
- Use environment variables for configuration
- Store secrets in secure vaults (e.g., AWS Secrets Manager)
- Rotate credentials regularly

```python
# Good
import os
api_key = os.getenv('OPENAI_API_KEY')

# Bad
api_key = 'sk-1234567890abcdef'  # Never do this!
```

### Input Validation
- Validate all user inputs
- Sanitize data before database queries
- Use parameterized queries to prevent SQL injection
- Validate file uploads (type, size, content)

```python
from pydantic import BaseModel, validator

class VideoRequest(BaseModel):
    url: str
    quality: str = "720p"
    
    @validator('url')
    def validate_youtube_url(cls, v):
        if not v.startswith('https://youtube.com/') and \
           not v.startswith('https://youtu.be/'):
            raise ValueError('Invalid YouTube URL')
        return v
```

### Dependencies
- Keep dependencies up to date
- Review security advisories
- Use `pip-audit` or `safety` for Python
- Use `npm audit` for Node.js
- Pin dependency versions in production

## Testing Standards

### Test Structure
- Organize tests parallel to source code
- Name test files: `test_<module>.py`
- Use descriptive test function names

```python
def test_video_downloader_handles_invalid_url():
    """Test that VideoDownloader raises ValueError for invalid URLs."""
    downloader = VideoDownloader()
    with pytest.raises(ValueError):
        downloader.download('invalid-url')
```

### Test Coverage
- Aim for 80%+ code coverage
- Focus on critical business logic
- Test edge cases and error conditions
- Don't test framework code or external libraries

### Mocking
- Mock external services (APIs, databases)
- Use fixtures for common test data
- Keep mocks simple and focused

```python
@pytest.fixture
def mock_video_data():
    return {
        'id': 'test123',
        'title': 'Test Video',
        'duration': 120
    }

def test_process_video(mock_video_data, mocker):
    mock_download = mocker.patch('services.agent.download_video')
    mock_download.return_value = mock_video_data
    
    result = process_video('test-url')
    assert result['id'] == 'test123'
```

## Performance Guidelines

### Python
- Use generators for large datasets
- Leverage async/await for I/O operations
- Profile code before optimizing
- Use appropriate data structures

### Database
- Add indexes for frequently queried fields
- Use connection pooling
- Batch operations when possible
- Monitor slow queries

### Caching
- Cache expensive computations
- Use Redis for distributed caching
- Set appropriate TTLs
- Implement cache invalidation strategies

## Code Review Checklist

- [ ] Code follows style guidelines
- [ ] No hardcoded secrets or credentials
- [ ] Error handling is appropriate
- [ ] Tests added/updated and passing
- [ ] Documentation updated
- [ ] No unnecessary dependencies added
- [ ] Performance considerations addressed
- [ ] Security implications reviewed
- [ ] Backwards compatibility maintained

## Tools and Automation

### Linting and Formatting
- **Python**: `black`, `flake8`, `pylint`, `mypy`
- **JavaScript**: `eslint`, `prettier`

### Pre-commit Hooks
Install pre-commit hooks to enforce standards:

```bash
pip install pre-commit
pre-commit install
```

### CI/CD Checks
All pull requests should pass:
- Linting
- Type checking
- Unit tests
- Code coverage threshold
- Security scanning

## Questions?

If you're unsure about any coding standard or best practice, please:
1. Check existing code for examples
2. Ask in team chat or discussions
3. Propose changes to these standards via PR

These standards are living documents and can be updated as the project evolves.
