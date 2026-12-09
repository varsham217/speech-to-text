# Real-time Speech-to-Text (Hindi + English)

FastAPI + faster-whisper (open-source Whisper, self-hosted) + SQLite/PostgreSQL. Browser mic → WebSocket → live transcript → saved to DB → dashboard with Create / Read / Update / Delete.

## Run locally
    pip install -r requirements.txt
    uvicorn main:app --reload      # open http://localhost:8000 (mic works on localhost)

Env vars: `DATABASE_URL` (default SQLite; use `postgresql://user:pw@host/db` for Postgres), `WHISPER_MODEL` (`base` fast, `small` default, `medium` more accurate for Hinglish).

## Deploy (needs HTTPS for the mic)
Push to GitHub, then create a Web Service from the repo on Render / Railway / Fly.io (Dockerfile included). Add a free Postgres and set `DATABASE_URL`.

## API
GET/POST `/api/transcriptions`, PUT/DELETE `/api/transcriptions/{id}`, WebSocket `/ws/transcribe` (send 16 kHz float32 PCM, send text `stop` to save).
