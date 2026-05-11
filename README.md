# ColorIQ - Color Palette Extraction Service

A production-ready FastAPI service for extracting dominant color palettes from images, with both React and Streamlit UIs.

## Features

- 🎨 Extract dominant colors from images using KMeans clustering
- 🖼️ Support for raster formats (PNG, JPEG, WebP, GIF, BMP) and SVG
- 🔒 SSRF-protected URL fetching
- 💾 Optional Redis caching for improved performance
- 🔑 Optional API key authentication
- 🐳 Fully dockerized with Docker Compose
- ⚛️ Modern React frontend
- 📊 Alternative Streamlit UI for quick testing

## Quick Start

```bash
# Clone the repository
git clone https://github.com/abdussamadbello/color-detector.git
cd color-detector

# Build and start all services
docker compose build
docker compose up -d

# Access the services
# React Frontend: http://localhost:3000
# Streamlit UI: http://localhost:8501
# API Documentation: http://localhost:8000/docs
# API Base: http://localhost:8000/api/v1
```

## Services

### React Frontend (Port 3000)
Modern web interface with:
- File upload or URL input
- Adjustable parameters (palette size, colors, resize, alpha)
- Visual color swatches
- JSON response viewer
- Responsive design

### Streamlit UI (Port 8501)
Quick testing interface with similar features to React frontend

### FastAPI Backend (Port 8000)
RESTful API service with full documentation at `/docs`

## Documentation

- **[README-coloriq.md](README-coloriq.md)** - Detailed setup and configuration guide
- **[EXAMPLES.md](EXAMPLES.md)** - API usage examples and testing scenarios
- **[IMPLEMENTATION.md](IMPLEMENTATION.md)** - Technical implementation details

## API Usage

### Analyze Image from URL

```bash
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=https://example.com/image.jpg" \
  -F "palette=8" \
  -F "top=8"
```

### Analyze Uploaded Image

```bash
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "file=@/path/to/image.png" \
  -F "palette=8" \
  -F "top=8"
```

### Response Format

```json
{
  "id": "abc123",
  "input": {
    "source": "url",
    "palette": 8,
    "top": 8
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

- **Frontend**: React web app with TypeScript (Port 3000)
- **Alternative UI**: Streamlit app for quick testing (Port 8501)
- **Backend**: FastAPI service with color extraction using scikit-learn KMeans (Port 8000)
- **Cache**: Optional Redis for caching analysis results

## Configuration

### Enabling Redis (Optional)

Redis caching is disabled by default. To enable it:

1. Edit `docker-compose.yml` and uncomment the Redis service:
```yaml
redis:
  image: redis:7-alpine
  ports:
    - "6379:6379"
```

2. Update backend environment in `docker-compose.yml`:
```yaml
backend:
  environment:
    REDIS_ENABLED: "true"
    REDIS_URL: "redis://redis:6379/0"
```

3. Rebuild and restart:
```bash
docker compose down
docker compose build
docker compose up -d
```

### Other Configuration

Copy and customize the configuration files:

```bash
# Backend environment
cp backend/.env.example backend/.env

# Docker Compose overrides
cp docker-compose.override.yml.example docker-compose.override.yml
```

Key environment variables:

- `API_KEYS` - Comma-separated API keys (empty = open access)
- `REDIS_URL` - Redis connection URL
- `MAX_UPLOAD_MB` - Maximum file size
- `RESIZE_MAX_DEFAULT` - Default max image dimension

## Security

✅ **All dependencies vetted** - No known vulnerabilities  
✅ **SSRF protection** - Blocks private IPs, localhost, internal hostnames  
✅ **Input validation** - All parameters validated  
✅ **CodeQL verified** - 0 security alerts  

## Development

See [IMPLEMENTATION.md](IMPLEMENTATION.md) for detailed technical information.

## License

MIT

## Contributing

Contributions welcome! Please open an issue or submit a pull request.
