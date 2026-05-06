# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ATRAC Encode/Decode Server — a FastAPI application that wraps a Windows-only ATRAC encoder (`psp_at3tool.exe` from the Sony PSP SDK) running under Wine. Originally designed for integration with Web MiniDisc Pro.

The encoder binary `psp_at3tool.exe` must be present in the repo root before building. It is not provided in the repository.

## Common Commands

```bash
# Build the Docker image (required before first run)
docker build -t mdencoder .

# Run via docker-compose (uses pre-built mdencoder:latest image)
docker-compose up -d
docker-compose down

# Run directly
docker run -d --name mdEncoder -p 5000:5000 mdencoder

# API docs available at
http://localhost:5000/docs
```

There is no test suite, linter, or local dev workflow — the app only runs inside the Docker container because it depends on Wine + a custom-built ffmpeg.

## Architecture

The service has three endpoints, all in [main.py](main.py):

- `POST /encode` — wav → ATRAC. Pipes the upload directly to `psp_at3tool.exe -e` via Wine.
- `POST /transcode` — arbitrary audio → ATRAC. First runs ffmpeg to normalize to 2-channel 44.1kHz wav (with optional `loudnorm` or ReplayGain), then encodes via Wine.
- `POST /decode` — ATRAC → wav. Runs `psp_at3tool.exe -d` via Wine.

ATRAC bitrate variants (LP2/LP4/LP105 and PLUS48–PLUS352) are defined as an enum in [utils.py](utils.py) along with their kbps mapping. The shared `do_encode` helper in utils handles the Wine subprocess call.

Files flow through `NamedTemporaryFile` for uploads and uuid4-named paths in `gettempdir()` for outputs. Cleanup is deferred via FastAPI `BackgroundTasks` after the response is sent.

## Dockerfile structure

Two-stage build:

1. **Builder stage** — clones `acoustid/ffmpeg-build`, appends extra configure flags (pcm_s16le encoder, wav muxer, loudnorm/aresample/replaygain/volume filters) to `common.sh`, then builds a static ffmpeg. This stage requires `nasm` (in addition to yasm) — without it, ffmpeg's configure fails on x86 assembly checks.
2. **Runtime stage** — `python:3.11-slim` with `wine32` (i386 architecture enabled), the static ffmpeg copied from the builder, the PSP at3tool exe, and Python deps. Wine prefix is initialized at `/wine32` with `WINEARCH=win32`.

On startup, [main.py](main.py:24) runs `wineserver -p` to persist the Wine server across requests (avoids cold-start cost per encode).
