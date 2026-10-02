# SearchVideos — Video-Context Search Engine (RAG)

Upload a video (or paste a YouTube link), and search *inside* it using natural language.
SearchVideos transcribes the audio, captions the visual frames, embeds both into a vector
store, and retrieves the most relevant moments with timestamps — so you can jump straight
to the part of the video you're looking for.

## How it works

```
Video (upload / YouTube via yt-dlp)
        │
        ├── Audio  ──► Whisper ASR ──► transcript segments
        └── Frames ──► BLIP captioning ──► visual descriptions
                              │
                  Time-window chunking (default 20s)
                              │
          Sentence-Transformers embeddings (all-MiniLM-L6-v2)
                              │
                       ChromaDB vector store
                              │
   Natural-language query ──► embed ──► top-k similar chunks ──► timestamped results
```

## Tech stack

- **Backend:** FastAPI, SQLAlchemy + PostgreSQL, Alembic, JWT auth (python-jose, bcrypt)
- **ML pipeline:** OpenAI Whisper, BLIP (Hugging Face Transformers), Sentence-Transformers, ChromaDB, OpenCV, ffmpeg, yt-dlp
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, React Router, Axios

## Project structure

```
backend/
  main.py            FastAPI app entry point
  routers/           auth, videos, search endpoints
  services/          ingestion, search, video logic
  pipeline/          audio, frames, chunker, embedder, vector store
  models/            SQLAlchemy models and Pydantic schemas
  alembic/           database migrations
frontend/
  src/               pages, components, hooks, auth context
```

## Getting started

### Prerequisites
- Python 3.10+, Node.js 18+, PostgreSQL
- [ffmpeg](https://ffmpeg.org/) installed and on your `PATH`
- (Optional) a CUDA GPU for faster Whisper/BLIP inference

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # then edit DATABASE_URL etc.
alembic upgrade head            # or let the app create tables on startup
uvicorn main:app --reload
```

API docs are served at <http://localhost:8000/docs>.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The app runs at <http://localhost:5173>.

## Configuration (`backend/.env`)

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | — | PostgreSQL connection string |
| `WHISPER_MODEL` | `base` | Whisper model size |
| `FRAME_INTERVAL_SECONDS` | `3` | Seconds between sampled frames |
| `CHUNK_WINDOW_SECONDS` | `20` | Length of each searchable chunk |
| `EMBEDDING_MODEL` | `all-MiniLM-L6-v2` | Sentence-Transformers model |
| `CHROMA_PERSIST_DIR` | `../chroma_data` | Vector store location |
| `VIDEO_STORAGE_DIR` | `./storage/videos` | Where uploads are stored |
| `MAX_UPLOAD_SIZE_MB` | `500` | Upload size limit |

## API overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register`, `/api/auth/login` | Create account / sign in |
| GET | `/api/auth/me` | Current user |
| POST | `/api/videos/upload` | Upload a video file |
| POST | `/api/videos/youtube` | Ingest a YouTube URL |
| GET | `/api/videos`, `/api/videos/{id}` | List / fetch videos |
| GET | `/api/videos/{id}/chunks` | Transcript + caption chunks |
| GET | `/api/videos/{id}/stream` | Stream the video |
| DELETE | `/api/videos/{id}` | Delete a video |
| POST | `/api/search` | Semantic search across (or within) videos |
