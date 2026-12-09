# Real-time Speech-to-Text (Hindi + English)

Speak in Hindi, English, or a mix of both and see the words appear live. Transcripts are saved to a database and shown in a dashboard where you can edit and delete them.

- **Live demo:** https://varsham17-speech-to-text.hf.space (free Space, may need a restart if paused)
- **Stack:** FastAPI, faster-whisper (open-source Whisper, self-hosted), SQLAlchemy (SQLite or PostgreSQL), plain HTML/JS frontend

## How it works

1. The browser captures the microphone at 16 kHz and streams audio over a WebSocket (`/ws/transcribe`).
2. The server transcribes a rolling window every 2 seconds and sends back the partial text.
3. On "Stop and save", the final text is stored in the database.
4. The History list uses the REST API for create, read, update and delete.

## Run locally

Requires Python 3.10 or newer and Chrome.

### Windows
```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
set WHISPER_MODEL=base
uvicorn main:app --reload
```

### Mac / Linux
```
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
export WHISPER_MODEL=base
uvicorn main:app --reload
```

Open http://localhost:8000, allow the microphone, and click **Start recording**.
The first start downloads the Whisper model, which can take a few minutes.

## Configuration

| Variable | Default | Notes |
|---|---|---|
| `WHISPER_MODEL` | `small` | `base` is fastest, `small` is balanced, `medium` is best for mixed Hindi and English but needs more RAM |
| `DATABASE_URL` | `sqlite:///./app.db` | For PostgreSQL use `postgresql://user:password@host/dbname` and install `psycopg2-binary` |

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/transcriptions` | List all transcripts |
| POST | `/api/transcriptions` | Create a transcript |
| PUT | `/api/transcriptions/{id}` | Update the text |
| DELETE | `/api/transcriptions/{id}` | Delete a transcript |
| WebSocket | `/ws/transcribe` | Send 16 kHz float32 audio; send the text `stop` to save |

## Troubleshooting

- **`Directory 'static' does not exist`:** `index.html` must be inside a folder named `static`.
- **Microphone blocked:** allow access in the browser's address bar. The mic only works on `localhost` or HTTPS.
- **Transcription is slow:** use `WHISPER_MODEL=base`.
- **`psycopg2-binary` fails to install:** it is only needed for PostgreSQL, so remove it for local SQLite use.

## Deploy

Build with the included Dockerfile on Hugging Face Spaces (Docker SDK, port 7860), Render or Railway. HTTPS is required for the microphone.
