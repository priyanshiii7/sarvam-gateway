# Sarvam Gateway 🇮🇳

A production-ready FastAPI gateway for [Sarvam AI](https://sarvam.ai) APIs — adding **Redis caching**, **concurrent batch processing**, **structured request logging**, and **consistent error handling** on top of the official SDK.

## Why this exists

The official `sarvamai` SDK is great for single calls. But in production, you need:

| Problem | This gateway's solution |
|---|---|
| Same text translated 100 times → 100 API calls | Redis cache — 1 call, 99 hits |
| No batch translation endpoint | `/translate/batch` — N texts, concurrent async execution |
| Silent failures, no observability | Structured JSON logging with latency on every request |
| Inconsistent error formats | Unified `{"detail": "..."}` on all errors |

## Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/translate/` | Translate single text (cached) |
| POST | `/translate/batch` | Translate up to 50 texts concurrently |
| POST | `/detect/language` | Detect input language (cached) |
| POST | `/speech/tts` | Text → Audio (WAV) |
| POST | `/speech/stt` | Audio → Transcript |
| GET | `/health` | Service health check |

## Quick start

```bash
# 1. Clone and install
git clone https://github.com/yourusername/sarvam-gateway
cd sarvam-gateway
pip install -r requirements.txt

# 2. Set your API key (get one free at dashboard.sarvam.ai)
cp .env.example .env
# Edit .env and paste your SARVAM_API_KEY

# 3. Start Redis
docker run -d -p 6379:6379 redis:7-alpine

# 4. Run
uvicorn app.main:app --reload
```

Open `http://localhost:8000/docs` — interactive API docs are auto-generated.

## Or run everything with Docker

```bash
cp .env.example .env  # fill in your API key
docker-compose up
```

## Example: Batch translation

```bash
curl -X POST http://localhost:8000/translate/batch \
  -H "Content-Type: application/json" \
  -d '{
    "texts": ["Hello", "Good morning", "How are you?"],
    "source_language_code": "auto",
    "target_language_code": "hi-IN"
  }'
```

Response:
```json
{
  "results": [
    {"original_text": "Hello", "translated_text": "नमस्ते", "cached": false},
    {"original_text": "Good morning", "translated_text": "शुभ प्रभात", "cached": false},
    {"original_text": "How are you?", "translated_text": "आप कैसे हैं?", "cached": false}
  ],
  "total": 3,
  "target_language_code": "hi-IN"
}
```

Second call with same texts → all `"cached": true`, sub-millisecond response.

## Architecture

```
Client
  │
  ▼
FastAPI (uvicorn)
  │
  ├── Logging Middleware (every request timed + logged as JSON)
  │
  ├── /translate  ──→  Redis Cache ──→ Sarvam SDK
  ├── /translate/batch  ──→  asyncio.gather (concurrent) ──→ Sarvam SDK
  ├── /detect  ──→  Redis Cache ──→ Sarvam SDK
  └── /speech  ──→  Sarvam SDK (no cache — binary data)
```

## Supported languages

`hi-IN` Hindi · `bn-IN` Bengali · `gu-IN` Gujarati · `kn-IN` Kannada · `ml-IN` Malayalam · `mr-IN` Marathi · `od-IN` Odia · `pa-IN` Punjabi · `ta-IN` Tamil · `te-IN` Telugu · `en-IN` English

Built with ❤️ for India's developer ecosystem.  
Feedback or issues → open a GitHub issue.
