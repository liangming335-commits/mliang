# Contributing Guidelines

Thank you for considering contributing to this project! This document outlines the process and guidelines for contributing.

## Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Documentation](#documentation)

## Code of Conduct

### Our Standards
- Be respectful and inclusive
- Welcome constructive feedback
- Focus on what is best for the community
- Show empathy towards other community members

### Unacceptable Behavior
- Harassment or discriminatory language
- Trolling or insulting comments
- Publishing others' private information
- Other conduct which could reasonably be considered inappropriate

## Getting Started

### Prerequisites
1. Fork the repository
2. Clone your fork locally
3. Set up the development environment (see README.md)
4. Create a new branch for your work

### Setting Up Development Environment

```bash
# Clone your fork
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# Add upstream remote
git remote add upstream https://github.com/<organization>/<repo-name>.git

# Install dependencies
docker-compose up -d
```

## Development Workflow

### 1. Create a Feature Branch

```bash
# Update your local main branch
git checkout main
git pull upstream main

# Create a new feature branch
git checkout -b feature/your-feature-name
```

### Branch Naming Conventions
- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code refactoring
- `test/` - Test additions or modifications
- `chore/` - Maintenance tasks

### 2. Make Your Changes
- Write clean, maintainable code
- Follow the coding standards (see CODING_STANDARDS.md)
- Add tests for new functionality
- Update documentation as needed

### 3. Commit Your Changes

```bash
# Stage your changes
git add .

# Commit with a descriptive message
git commit -m "feat: add video frame extraction to youtu-agent"
```

### Commit Message Format
We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, missing semicolons, etc.)
- `refactor`: Code refactoring without functionality changes
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Example:**
```
feat(agent): implement YouTube video download

- Add yt-dlp integration
- Support multiple video quality options
- Add error handling for network issues

Closes #123
```

### 4. Push and Create Pull Request

```bash
# Push to your fork
git push origin feature/your-feature-name
```

Then create a pull request through GitHub's web interface.

## Pull Request Process

### Before Submitting
- [ ] Code follows the project's coding standards
- [ ] Tests pass locally (`pytest`)
- [ ] New tests added for new functionality
- [ ] Documentation updated (if applicable)
- [ ] No merge conflicts with main branch
- [ ] Commits are clean and well-organized

### PR Description Template

```markdown
## Description
Brief description of what this PR does

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
Describe the tests you ran and how to reproduce them

## Screenshots (if applicable)
Add screenshots for UI changes

## Checklist
- [ ] My code follows the style guidelines
- [ ] I have performed a self-review
- [ ] I have commented my code where necessary
- [ ] I have updated the documentation
- [ ] My changes generate no new warnings
- [ ] I have added tests that prove my fix/feature works
- [ ] New and existing tests pass locally
```

### Review Process
1. At least one maintainer must review and approve
2. All CI checks must pass
3. Resolve all review comments
4. Maintainer will merge once approved

### After Your PR is Merged
- Delete your feature branch
- Update your local main branch
- Celebrate! 🎉

## Coding Standards

Please refer to [CODING_STANDARDS.md](CODING_STANDARDS.md) for detailed coding standards including:
- Python style guidelines (PEP 8)
- JavaScript/TypeScript conventions
- Naming conventions
- File organization
- Best practices

## Testing Guidelines

### Writing Tests
- Write tests for all new features
- Maintain or improve code coverage
- Use descriptive test names
- Follow AAA pattern (Arrange, Act, Assert)

### Test Structure

```python
def test_feature_name_scenario():
    # Arrange
    setup_data = create_test_data()
    
    # Act
    result = function_under_test(setup_data)
    
    # Assert
    assert result == expected_value
```

### Running Tests

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/test_agent.py

# Run with coverage
pytest --cov=services --cov-report=html
```

## Documentation

### Code Documentation
- Add docstrings to all functions, classes, and modules
- Use clear, concise language
- Include examples for complex functionality

### Python Docstring Format

```python
def process_video(video_url: str, quality: str = "720p") -> dict:
    """
    Download and process a YouTube video.
    
    Args:
        video_url: The URL of the YouTube video
        quality: Video quality to download (default: "720p")
    
    Returns:
        Dictionary containing video metadata and file path
    
    Raises:
        ValueError: If video_url is invalid
        NetworkError: If download fails
    
    Example:
        >>> result = process_video("https://youtube.com/watch?v=...")
        >>> print(result['title'])
        'Video Title'
    """
    # Implementation
    pass
```

### API Documentation
- Document all API endpoints
- Include request/response examples
- Specify error codes and messages

### README Updates
- Update README.md when adding major features
- Keep setup instructions current
- Document new environment variables or configuration

## Questions or Issues?

- Check existing issues and discussions
- Create a new issue for bugs or feature requests
- Join our community chat (link TBD)
- Contact maintainers at (contact info TBD)

## Recognition

Contributors will be recognized in:
- CONTRIBUTORS.md file
- Release notes
- Project documentation

Thank you for contributing! 🚀
