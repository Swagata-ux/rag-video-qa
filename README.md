# Single-video lecture search

A standalone copy of the timestamped video search app, in its own folder outside `padho_with_pratyush_Ai_Enginner`.

Target video: [What is Retrieval-Augmented Generation (RAG)?](https://www.youtube.com/watch?v=T-D1OfcDW1M) by IBM Technology.

## Current setup

The video has been transcribed and split into five timestamped passages. The transcript and Qdrant index live under `.ytrag/` in this folder. The project is configured to use the small Whisper model on CPU; the audio file is discarded after transcription to save space.

Run commands from this folder. Dependencies are pinned in `uv.lock` and installed in `.venv`:

```bash
uv run ytrag reindex --transcripts transcripts
uv run ytrag search "What is RAG and why is it useful?"
uv run ytrag serve
```

Then open http://127.0.0.1:8000. Search returns the best matching timestamp and a YouTube jump link. The web page also has an optional generated explanation feature; it needs a `GEMINI_API_KEY` or `GROQ_API_KEY` in `.env`. Search itself does not need either key.

## Rebuild or customize

To recreate the index from the video, run:

```bash
uv run ytrag ingest --playlist "https://www.youtube.com/watch?v=T-D1OfcDW1M" --limit 1
```

The project uses `yt-dlp` for audio, `faster-whisper` for timestamped transcription, a local sentence embedding model for meaning-based matching, and Qdrant for the vector index. The first install/model download needs internet access. Change chunk size or embedding settings in `.env` and use `uv run ytrag reindex` to rebuild from the cached transcript without transcribing again.
