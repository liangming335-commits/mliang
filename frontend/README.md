# Frontend Application

Interactive Streamlit-based web interface for the YouTube Content Analysis Platform.

## Features

- Video submission and management
- Natural language query interface
- Knowledge graph visualization
- Results display with source attribution
- Analytics and insights dashboard
- Responsive and user-friendly design

## Technology Stack

- Python 3.10+
- Streamlit
- Plotly (interactive visualizations)
- NetworkX (graph visualization)
- Requests (API client)
- Pandas (data manipulation)

## Setup

### Prerequisites

- Python 3.10+
- Backend API service running
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Installation

```bash
cd frontend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Configuration

Create a `.env` file or set environment variables:

```
BACKEND_API_URL=http://localhost:8000
API_TIMEOUT=30
STREAMLIT_PORT=8501
STREAMLIT_SERVER_HEADLESS=true
MAX_UPLOAD_SIZE=100
```

Or create a `.streamlit/config.toml` file:

```toml
[server]
port = 8501
headless = true
enableCORS = false

[client]
toolbarMode = "minimal"

[theme]
primaryColor = "#FF4B4B"
backgroundColor = "#FFFFFF"
secondaryBackgroundColor = "#F0F2F6"
textColor = "#262730"
font = "sans serif"
```

## Running

### Development

```bash
streamlit run app.py
```

The application will be available at http://localhost:8501

### Production

```bash
streamlit run app.py --server.port 8501 --server.address 0.0.0.0
```

### Docker

```bash
docker build -t frontend -f ../infra/docker/frontend.Dockerfile .
docker run -p 8501:8501 frontend
```

## Project Structure

```
frontend/
├── app.py                      # Main application entry point
├── pages/                      # Multi-page app structure
│   ├── 1_📤_Upload.py         # Video upload page
│   ├── 2_📚_Browse.py         # Browse processed videos
│   ├── 3_🔍_Query.py          # Query interface
│   ├── 4_🕸️_Graph.py          # Graph visualization
│   └── 5_📊_Analytics.py      # Analytics dashboard
├── components/                 # Reusable UI components
│   ├── __init__.py
│   ├── video_card.py          # Video display component
│   ├── query_input.py         # Query input component
│   ├── graph_viz.py           # Graph visualization component
│   └── results_display.py     # Results display component
├── utils/                      # Utilities
│   ├── __init__.py
│   ├── api_client.py          # Backend API client
│   ├── cache.py               # Caching utilities
│   └── formatting.py          # Display formatting helpers
├── styles/                     # Custom CSS
│   └── main.css
├── assets/                     # Static assets
│   ├── logo.png
│   └── favicon.ico
├── .streamlit/                 # Streamlit configuration
│   └── config.toml
├── requirements.txt
└── README.md
```

## Pages

### Home (`app.py`)
Landing page with:
- Project overview
- Quick start guide
- Recent activity
- System status

### Upload (`pages/1_📤_Upload.py`)
Submit videos for processing:
- YouTube URL input
- Quality selection (360p, 480p, 720p, 1080p)
- Processing options (frame interval, language)
- Upload status tracking

### Browse (`pages/2_📚_Browse.py`)
View all processed videos:
- Searchable video list
- Filtering by date, status, topics
- Video metadata display
- Quick actions (view, delete, reprocess)

### Query (`pages/3_🔍_Query.py`)
Natural language query interface:
- Question input with autocomplete
- Video selection filters
- Results with source attribution
- Related questions suggestions
- Export results

### Graph (`pages/4_🕸️_Graph.py`)
Interactive knowledge graph visualization:
- Node types: Videos, Topics, Entities, Concepts
- Relationship exploration
- Filtering and search
- Node details panel
- Export graph data

### Analytics (`pages/5_📊_Analytics.py`)
Statistics and insights:
- Processing statistics
- Topic distribution
- Entity frequency
- Query analytics
- System performance metrics

## API Client Usage

```python
from utils.api_client import APIClient

client = APIClient(base_url="http://localhost:8000")

# Submit video
response = client.submit_video(
    url="https://youtube.com/watch?v=...",
    quality="720p"
)
video_id = response["data"]["id"]

# Check status
status = client.get_video_status(video_id)

# Query
results = client.query(
    query="What topics are discussed?",
    video_ids=[video_id]
)

# Get graph data
graph = client.get_graph_data(video_ids=[video_id])
```

## Components

### Video Card Component

```python
from components.video_card import display_video_card

display_video_card(
    video_id="abc123",
    title="Video Title",
    thumbnail_url="https://...",
    duration=120,
    status="complete",
    topics=["AI", "Machine Learning"]
)
```

### Query Input Component

```python
from components.query_input import query_input

query, filters = query_input(
    suggestions=["What is...?", "How does...?"],
    video_options=video_list
)
```

### Graph Visualization Component

```python
from components.graph_viz import display_graph

display_graph(
    nodes=nodes_data,
    edges=edges_data,
    layout="force-directed",
    height=600
)
```

## Customization

### Styling

Custom CSS in `styles/main.css`:

```css
/* Custom button style */
.stButton>button {
    background-color: #FF4B4B;
    color: white;
    border-radius: 5px;
    padding: 0.5rem 1rem;
}

/* Custom card style */
.video-card {
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    padding: 1rem;
    margin: 0.5rem 0;
}
```

Load in Streamlit:

```python
def load_css():
    with open("styles/main.css") as f:
        st.markdown(f"<style>{f.read()}</style>", unsafe_allow_html=True)

load_css()
```

### Theme

Modify `.streamlit/config.toml` to customize colors and fonts.

## State Management

```python
import streamlit as st

# Initialize session state
if 'video_id' not in st.session_state:
    st.session_state.video_id = None

# Update state
st.session_state.video_id = "abc123"

# Access state
current_video = st.session_state.video_id
```

## Caching

```python
import streamlit as st

@st.cache_data(ttl=3600)  # Cache for 1 hour
def load_videos():
    return api_client.get_videos()

@st.cache_resource
def get_api_client():
    return APIClient(base_url=BACKEND_URL)
```

## Error Handling

```python
import streamlit as st

try:
    result = api_client.submit_video(url)
    st.success("Video submitted successfully!")
except requests.exceptions.ConnectionError:
    st.error("Cannot connect to backend service. Please check if it's running.")
except ValueError as e:
    st.warning(f"Invalid input: {e}")
except Exception as e:
    st.error(f"An error occurred: {e}")
    st.exception(e)  # Show full traceback in dev mode
```

## Testing

```bash
# Install test dependencies
pip install pytest streamlit-testing

# Run tests
pytest tests/

# Run with coverage
pytest --cov=. --cov-report=html tests/
```

## Development Tips

### Hot Reload
Streamlit automatically reloads when files change. Just save and refresh the browser.

### Debugging
```python
import streamlit as st

# Display debug info
st.write("Debug:", st.session_state)

# Expandable debug section
with st.expander("Debug Info"):
    st.json(debug_data)
```

### Layout
```python
import streamlit as st

# Columns
col1, col2, col3 = st.columns([2, 1, 1])
with col1:
    st.write("Main content")
with col2:
    st.write("Sidebar content")

# Containers
with st.container():
    st.write("Grouped content")

# Sidebar
with st.sidebar:
    st.write("Sidebar content")
```

## Performance

### Optimization Tips
- Use `@st.cache_data` for data loading
- Use `@st.cache_resource` for connection objects
- Minimize API calls in render loops
- Use pagination for large lists
- Load data asynchronously when possible

### Monitoring
- Enable Streamlit analytics in config
- Log user interactions
- Monitor page load times
- Track API response times

## Deployment

### Docker
```bash
docker build -t frontend .
docker run -p 8501:8501 -e BACKEND_API_URL=http://backend:8000 frontend
```

### Cloud Platforms
- **Streamlit Cloud**: Push to GitHub and connect
- **Heroku**: Use provided Procfile
- **AWS/GCP/Azure**: Deploy as container

## Troubleshooting

### App not loading
- Check backend service is running and accessible
- Verify BACKEND_API_URL is correct
- Check browser console for errors

### Slow performance
- Check network tab in browser devtools
- Profile API calls
- Review caching strategy
- Minimize rerender triggers

### Styling issues
- Clear browser cache
- Check CSS syntax
- Verify Streamlit version compatibility

## Future Enhancements

- [ ] User authentication and sessions
- [ ] Advanced search filters
- [ ] Batch video upload
- [ ] Real-time processing updates (WebSocket)
- [ ] Custom dashboards
- [ ] Mobile-responsive design improvements
- [ ] Dark mode support
- [ ] Keyboard shortcuts
- [ ] Accessibility improvements

## Contributing

See [CONTRIBUTING.md](../CONTRIBUTING.md) for guidelines.

## Resources

- [Streamlit Documentation](https://docs.streamlit.io)
- [Streamlit Gallery](https://streamlit.io/gallery)
- [Plotly Documentation](https://plotly.com/python/)

## License

[To be determined]
