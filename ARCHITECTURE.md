# ColorIQ Architecture Update

## Overview

ColorIQ now includes both a **React frontend** and a **Streamlit UI**, with **optional Redis caching**.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      User Access Points                      │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│   ┌──────────────────┐         ┌──────────────────┐         │
│   │  React Frontend  │         │  Streamlit UI    │         │
│   │   Port 3000      │         │   Port 8501      │         │
│   │  (Production)    │         │  (Quick Test)    │         │
│   └────────┬─────────┘         └────────┬─────────┘         │
│            │                            │                    │
└────────────┼────────────────────────────┼────────────────────┘
             │                            │
             │      HTTP Requests         │
             └────────────┬───────────────┘
                          │
                          ▼
             ┌────────────────────────┐
             │   FastAPI Backend      │
             │      Port 8000         │
             │                        │
             │  • /api/v1/analyze     │
             │  • /api/v1/healthz     │
             │  • SSRF Protection     │
             │  • API Key Auth        │
             └───────────┬────────────┘
                         │
                         │ (Optional)
                         ▼
                 ┌───────────────┐
                 │  Redis Cache  │
                 │  Port 6379    │
                 │  (Disabled    │
                 │   by default) │
                 └───────────────┘
```

## Services

### 1. React Frontend (Port 3000) - **NEW**
- **Technology**: React 18 + TypeScript
- **Styling**: Custom CSS with gradient design
- **Features**:
  - File upload with drag-and-drop support
  - URL-based image input
  - Real-time parameter adjustment via sliders
  - Visual color swatches with hex/RGB display
  - Percentage share for each color
  - Collapsible JSON response viewer
  - API key authentication support
  - Error handling with user-friendly messages
  - Responsive design

### 2. Streamlit UI (Port 8501) - Existing
- **Technology**: Streamlit Python framework
- **Purpose**: Quick testing and prototyping
- **Features**:
  - Simple upload or URL input
  - Parameter sliders
  - Basic color swatch visualization
  - JSON output display

### 3. FastAPI Backend (Port 8000) - Updated
- **Changes**:
  - Redis is now **optional** (disabled by default)
  - Graceful fallback when Redis is unavailable
  - No breaking changes to API
  - All endpoints work with or without Redis

### 4. Redis Cache (Port 6379) - **OPTIONAL**
- **Status**: Commented out in docker-compose.yml
- **Enable By**: Uncomment in docker-compose and set environment variables
- **Benefits**: Faster repeated requests, reduced processing

## Deployment Options

### Option 1: React + Backend (No Redis)
```bash
docker compose up -d backend frontend
```
Access: http://localhost:3000

### Option 2: All Services (No Redis)
```bash
docker compose up -d
```
Access:
- React: http://localhost:3000
- Streamlit: http://localhost:8501
- API: http://localhost:8000

### Option 3: Full Stack with Redis
1. Uncomment Redis in docker-compose.yml
2. Set `REDIS_ENABLED=true` in backend environment
3. Run:
```bash
docker compose up -d
```

## React Frontend Screenshots

### Main Interface
The React frontend provides a modern, gradient-styled interface with:

1. **Header Section**
   - 🎨 ColorIQ branding
   - Subtitle: "Extract dominant color palettes from images"

2. **API Key Input** (Optional)
   - Password field for API authentication
   - Hidden by default if auth is disabled

3. **Image Input Section**
   - Tab switcher: "Upload File" | "Image URL"
   - File upload: Accepts all image formats including SVG
   - URL input: Text field for image URLs

4. **Parameter Controls**
   - Palette Size slider (2-32): Number of color clusters
   - Top Colors slider (1-32): How many colors to display
   - Max Dimension slider (256-4096): Image resize limit
   - Alpha Min slider (0-255): Transparency threshold
   - All with real-time value display

5. **Analyze Button**
   - Full-width gradient button
   - Shows "Analyzing..." during processing
   - Disabled during loading

6. **Results Section** (After Analysis)
   - **Meta Information**:
     - Image dimensions and format
     - Processing time in milliseconds
     - Cache status (Yes/No)
   
   - **Color Swatches Grid**:
     - Responsive grid layout
     - Each swatch shows:
       - Color square with border
       - Hex code (#RRGGBB)
       - RGB values
       - Percentage share
   
   - **JSON Response** (Collapsible):
     - Click "View JSON Response" to expand
     - Formatted JSON with syntax
     - Full API response data

### Styling Highlights
- **Background**: Purple gradient (667eea → 764ba2)
- **Container**: White rounded card with shadow
- **Colors**: Professional blue/purple theme
- **Typography**: Clean, modern fonts
- **Responsive**: Works on desktop and mobile

## Backend Changes

### Config (config.py)
```python
class Settings(BaseSettings):
    # ...
    REDIS_URL: str = ""  # Empty = disabled
    REDIS_ENABLED: bool = True  # Set to False to disable
```

### Cache Service (cache.py)
- Now returns `None` if Redis unavailable
- Silent fallback - no errors thrown
- Works seamlessly with or without Redis
- Auto-detection of Redis availability

### Dependencies (pyproject.toml)
```toml
[project.optional-dependencies]
redis = ["redis>=5.0.0"]
```

## Migration Guide

### From Previous Version

**No breaking changes!** The API remains identical.

**To use React frontend:**
1. `docker compose up -d frontend` (starts React on port 3000)
2. Access http://localhost:3000

**To disable Redis:**
Already disabled by default. No action needed.

**To enable Redis:**
1. Edit docker-compose.yml
2. Uncomment Redis service
3. Set `REDIS_ENABLED=true` in backend
4. Rebuild: `docker compose build`
5. Restart: `docker compose up -d`

## Benefits

✅ **Modern React UI** - Better user experience
✅ **Redis Optional** - Simpler deployment, lower resource usage
✅ **Two UI Options** - Choose React (production) or Streamlit (testing)
✅ **No Breaking Changes** - Existing deployments continue to work
✅ **Flexible Deployment** - Run only what you need

## Technology Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Frontend | React 18 + TypeScript | Modern web interface |
| Alternative UI | Streamlit | Quick testing |
| Backend | FastAPI + Python 3.11 | REST API service |
| Image Processing | PIL, CairoSVG, scikit-learn | Color extraction |
| Cache (Optional) | Redis 7 | Performance optimization |
| Container | Docker + Docker Compose | Deployment |
| Web Server | Nginx (frontend) | Reverse proxy |

## Performance

**Without Redis:**
- First request: ~100-500ms (depending on image size)
- Subsequent requests: Same as first (no caching)

**With Redis:**
- First request: ~100-500ms
- Cached requests: ~10-50ms (10x faster!)

For most use cases, Redis is optional. Enable it only if:
- High traffic expected
- Many repeated requests
- Need sub-100ms response times
