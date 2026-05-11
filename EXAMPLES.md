# Example Usage and Testing

This document provides examples of how to use the ColorIQ API.

## Testing with cURL

### 1. Health Check

```bash
curl http://localhost:8000/api/v1/healthz
```

Expected response:
```json
{
  "status": "ok",
  "version": "1.0.0"
}
```

### 2. Analyze Image from URL (No Auth)

```bash
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=https://upload.wikimedia.org/wikipedia/commons/thumb/6/6b/Bitmap_VS_SVG.svg/1200px-Bitmap_VS_SVG.svg.png" \
  -F "palette=8" \
  -F "top=5"
```

### 3. Analyze Image from File Upload

```bash
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "file=@/path/to/your/image.png" \
  -F "palette=8" \
  -F "top=8" \
  -F "resize_max=1200" \
  -F "alpha_min=1"
```

### 4. With API Key Authentication

First, set API_KEYS environment variable in docker-compose.yml:
```yaml
environment:
  API_KEYS: "dev-key-123,prod-key-456"
```

Then use the Bearer token:
```bash
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -H "Authorization: Bearer dev-key-123" \
  -F "image_url=https://example.com/image.jpg" \
  -F "palette=8"
```

## Testing with Python

```python
import requests

# Example 1: Analyze from URL
url = "http://localhost:8000/api/v1/analyze"
data = {
    "image_url": "https://upload.wikimedia.org/wikipedia/commons/thumb/6/6b/Bitmap_VS_SVG.svg/1200px-Bitmap_VS_SVG.svg.png",
    "palette": "8",
    "top": "8",
    "resize_max": "1200",
    "alpha_min": "1"
}

response = requests.post(url, data=data)
result = response.json()
print(f"Found {len(result['colors'])} colors")
for color in result['colors']:
    print(f"  Rank {color['rank']}: {color['hex']} - {color['share']*100:.2f}%")

# Example 2: Upload file
with open("test_image.png", "rb") as f:
    files = {"file": ("test_image.png", f)}
    data = {"palette": "8", "top": "8"}
    response = requests.post(url, data=data, files=files)
    result = response.json()
    print(f"Processing took {result['meta']['processing_ms']}ms")
```

## Testing SSRF Protection

The API has SSRF protection. These requests should be blocked:

```bash
# Blocked: Private IP
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=http://192.168.1.1/image.jpg" \
  -F "palette=8"
# Expected: 400 error - "Access to private/internal IP addresses is not allowed"

# Blocked: Localhost
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=http://localhost/image.jpg" \
  -F "palette=8"
# Expected: 400 error - "Access to localhost is not allowed"

# Blocked: Non-HTTP scheme
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=file:///etc/passwd" \
  -F "palette=8"
# Expected: 400 error - "Only HTTP and HTTPS URLs are allowed"
```

## Testing Cache

Run the same request twice to test Redis caching:

```bash
# First request - should be slow
time curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=https://upload.wikimedia.org/wikipedia/commons/thumb/6/6b/Bitmap_VS_SVG.svg/1200px-Bitmap_VS_SVG.svg.png" \
  -F "palette=8"

# Second request - should be fast (cached)
time curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=https://upload.wikimedia.org/wikipedia/commons/thumb/6/6b/Bitmap_VS_SVG.svg/1200px-Bitmap_VS_SVG.svg.png" \
  -F "palette=8"
```

The second response should have `"cached": true` in the meta field.

## Expected Response Format

```json
{
  "id": "a1b2c3d4e5f6g7h8i9j0",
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
    },
    {
      "rank": 2,
      "hex": "#33FF57",
      "rgb": [51, 255, 87],
      "count": 10000,
      "share": 0.020833
    }
  ],
  "meta": {
    "processing_ms": 145,
    "cached": false,
    "version": "1.0.0"
  }
}
```

## Parameter Validation

Invalid parameters are rejected:

```bash
# Too large palette
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=https://example.com/image.jpg" \
  -F "palette=100"
# Expected: 400 error - "Parameter out of bounds"

# Invalid resize_max
curl -X POST "http://localhost:8000/api/v1/analyze" \
  -F "image_url=https://example.com/image.jpg" \
  -F "resize_max=100"
# Expected: 400 error - "Parameter out of bounds"
```

## Supported Image Formats

- PNG
- JPEG/JPG
- WebP
- GIF
- BMP
- SVG (converted to PNG)

Test with various formats to ensure compatibility.
