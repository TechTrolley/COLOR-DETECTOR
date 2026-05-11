# ColorIQ — Dual Stack Color Palette Extractor

FastAPI backend + Streamlit UI for extracting dominant color palettes from images.

## Features

- **FastAPI** service with `/api/v1/analyze` endpoint
- **SVG supported** (rasterized via CairoSVG)
- **JSON outputs** with color palettes and metadata
- **Streamlit** mini-app for UX testing
- **Redis** for caching and improved performance
- **Docker Compose** for easy local deployment

## Quick Start

### Prerequisites

- Docker and Docker Compose
- Git

### Run Locally

1. **Build and start all services:**

```bash
docker compose build
docker compose up -d
```

2. **Access the services:**

- **API Documentation**: http://localhost:8000/docs
- **Streamlit UI**: http://localhost:8501
- **API Base URL**: http://localhost:8000/api/v1

3. **Test with Streamlit UI:**

- Open http://localhost:8501
- Set API Base to `http://backend/api/v1` (or `http://localhost:8000/api/v1` if accessing from host)
- Upload an image or paste an image URL
- Click "Analyze" to extract colors

### Configuration

Environment variables (set in `docker-compose.yml`):

- `API_KEYS`: Comma-separated API keys for authentication (empty = open access)
- `REDIS_URL`: Redis connection URL (default: `redis://redis:6379/0`)
- `MAX_UPLOAD_MB`: Maximum upload size in MB (default: 20)
- `RESIZE_MAX_DEFAULT`: Default max dimension for resizing (default: 1200)
- `SAMPLE_VISIBLE_MAX`: Max pixels to sample for clustering (default: 500,000)

## API Usage

### Health Check

```bash
curl http://localhost:8000/api/v1/healthz
```

### Analyze Image (URL)

```bash
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=https://upload.wikimedia.org/wikipedia/commons/6/6b/Bitmap_VS_SVG.svg" \
  -F "palette=8" \
  -F "top=8" \
  -F "resize_max=1200" \
  -F "alpha_min=1"
```

### Analyze Image (Upload)

```bash
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "file=@/path/to/image.png" \
  -F "palette=8" \
  -F "top=8"
```

### With API Key (if enabled)

```bash
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -H "Authorization: Bearer your-api-key" \
  -F "image_url=https://example.com/image.jpg" \
  -F "palette=8"
```

## API Parameters

- `file`: Image file upload (multipart/form-data)
- `image_url`: URL to fetch image from (alternative to file)
- `palette`: Number of color clusters (2-32, default: 8)
- `top`: Number of top colors to return (1-32, default: 8)
- `resize_max`: Max dimension for resizing (256-4096, default: 1200)
- `alpha_min`: Minimum alpha value for visible pixels (0-255, default: 1)

## Response Format

```json
{
  "id": "abc123",
  "input": {
    "source": "url",
    "palette": 8,
    "top": 8,
    "resize_max": 1200,
    "alpha_min": 1,
    "mime": "image/png"
  },
  "image": {
    "width": 800,
    "height": 600,
    "format": "PNG"
  },
  "colors": [
    {
      "rank": 1,
      "hex": "#FF5733",
      "rgb": [255, 87, 51],
      "count": 12500,
      "share": 0.026042
    }
  ],
  "meta": {
    "processing_ms": 145,
    "cached": false,
    "version": "1.0.0"
  }
}
```

## Architecture

```
coloriq/
├─ backend/
│  ├─ app/
│  │  ├─ api/api_v1/endpoints/analyze.py    # Main endpoint
│  │  ├─ schemas/analyze.py                 # Pydantic models
│  │  ├─ services/
│  │  │  ├─ image_io.py                     # Image loading (SVG-aware)
│  │  │  ├─ kmeans.py                       # Color extraction
│  │  │  └─ cache.py                        # Redis caching
│  │  ├─ core/
│  │  │  ├─ config.py                       # Settings
│  │  │  └─ security.py                     # API key auth
│  │  └─ main.py                            # FastAPI app
│  ├─ Dockerfile
│  └─ pyproject.toml
├─ streamlit/
│  ├─ app.py                                # UI for testing
│  ├─ requirements.txt
│  └─ Dockerfile
└─ docker-compose.yml
```

## Supported Formats

- **Raster**: PNG, JPEG, WebP, GIF, BMP
- **Vector**: SVG (converted to PNG via CairoSVG)

## Caching

Results are cached in Redis based on:
- Image content (SHA-256 hash)
- Analysis parameters

Cache TTL: 7 days (configurable in `cache.py`)

## Development

### Run Backend Locally (without Docker)

```bash
cd backend
pip install -e .
uvicorn app.main:app --reload --port 8000
```

### Run Streamlit Locally

```bash
cd streamlit
pip install -r requirements.txt
streamlit run app.py
```

### Environment Setup

Create `.env` file in `backend/` directory:

```env
API_KEYS=dev-key-123,test-key-456
REDIS_URL=redis://localhost:6379/0
MAX_UPLOAD_MB=20
RESIZE_MAX_DEFAULT=1200
SAMPLE_VISIBLE_MAX=500000
```

## Acceptance Checklist

- [x] Raster & SVG inputs return deterministic color JSON
- [x] Streamlit tester shows swatches and JSON
- [x] API key guard works (toggle `API_KEYS`)
- [x] Redis cache hits on repeated requests
- [x] Health check endpoint available
- [x] CORS configured for frontend access

## Troubleshooting

### Redis Connection Issues

Ensure Redis is running:
```bash
docker compose ps redis
```

### Image Processing Failures

Check logs:
```bash
docker compose logs backend
```

### Port Already in Use

Stop conflicting services or change ports in `docker-compose.yml`.

## License

MIT
