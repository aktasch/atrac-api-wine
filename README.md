# ATRAC Encode/Decode Server

A [FastAPI](https://fastapi.tiangolo.com/) application that wraps the Sony PSP SDK ATRAC encoder (`psp_at3tool.exe`) running under Wine. Originally designed for integration with [Web MiniDisc Pro](https://github.com/asivery/webminidisc).

## Setup

### Prerequisites

- Docker
- `psp_at3tool.exe` (from the Sony PSP SDK) — place in the repo root before building

### Building & Running

**Build the image:**

```bash
docker build -t mdencoder .
```

**Run with docker-compose:**

```bash
docker-compose up -d
docker-compose down
```

**Run directly:**

```bash
docker run -d --name mdEncoder -p 5000:5000 mdencoder
```

The API will be available at `http://localhost:5000/docs` (Swagger UI).

## API Endpoints

- `POST /encode` — encode WAV to ATRAC
- `POST /transcode` — convert arbitrary audio format to ATRAC (with optional loudness normalization or ReplayGain)
- `POST /decode` — decode ATRAC to WAV

## Supported ATRAC Formats

LP2, LP4, LP105, PLUS48, PLUS64, PLUS96, PLUS128, PLUS160, PLUS192, PLUS256, PLUS320, PLUS352

## Architecture Notes

The Docker image uses a two-stage build:
1. Builder stage compiles a static ffmpeg with custom audio filters (loudnorm, aresample, replaygain, volume)
2. Runtime stage includes Wine (32-bit), the compiled ffmpeg, Python 3.11, and the PSP at3tool

See [CLAUDE.md](CLAUDE.md) for detailed architecture information.
