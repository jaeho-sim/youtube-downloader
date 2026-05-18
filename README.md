# YouTube Video Downloader

Download YouTube videos as MP4 with quality selection.

## Stack

- **Frontend**: React + TypeScript (Vite 5)
- **Backend**: Node + TypeScript (Express)
- **Download engine**: yt-dlp

## Prerequisites

- Node.js 20+
- [yt-dlp](https://github.com/yt-dlp/yt-dlp) installed and on PATH
  ```bash
  brew install yt-dlp   # macOS
  ```

## Getting Started

### Backend

```bash
cd backend
npm install
npm run dev
```

Runs on `http://localhost:3001`

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Runs on `http://localhost:5173`

## API

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/info?url=<youtube-url>` | Returns title, thumbnail, duration, available formats |
| GET | `/api/download?url=<youtube-url>&format=<format-id>` | Streams MP4 to browser |

## Project Structure

```
youtube-downloader/
├── backend/
│   └── src/
│       └── index.ts
└── frontend/
    └── src/
        └── ...
```
