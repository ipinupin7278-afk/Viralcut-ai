# VIRALCUT AI

Local-first AI video clipper starter built with React, FastAPI, SQLite, FFmpeg and optional faster-whisper.

## Requirements
- Python 3.10+
- Node.js 18+
- FFmpeg installed and available on PATH
- Optional: enough RAM/CPU/GPU for faster-whisper. First model use may download open model weights.

## Run backend
```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```
API: http://127.0.0.1:8000
Docs: http://127.0.0.1:8000/docs

## Run frontend
In a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open the local URL printed by Vite.

## What works
- Project persistence in SQLite
- Video upload with size validation
- Video metadata probing through FFprobe
- Whisper transcription when `faster-whisper` is installed and enabled
- Heuristic highlight ranking from transcript segments (clearly labelled as an estimate)
- Clip rendering with FFmpeg
- SRT and VTT subtitle export
- Hook/title/description/hashtag suggestions grounded in transcript text
- Local file deletion and project history

## Honest limitations
This is a runnable foundation, not a claim that every professional editing feature is complete. Face/speaker tracking, animated word-level subtitle templates, multi-track timeline editing, GPU-aware 4K rendering, resumable multipart uploads, and robust distributed real-time job queues need further implementation and testing. Viral scores are heuristic estimates, never guarantees. If Whisper is unavailable, transcription endpoints return a clear error rather than fabricated transcript data.

All processing is local to the machine running the backend. Do not expose this development server publicly without authentication, upload limits, malware scanning, HTTPS, and hardened storage.
