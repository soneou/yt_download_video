# YT Download Studio

A modern React + Vite UI with a local Node/Express backend for downloading permitted YouTube videos and queueing Shorts from a channel/profile link.

## Important legal note
Use this only for videos you own, videos you have permission to download, or videos with a license that allows download/reuse. Respect YouTube's Terms of Service and copyright law.

## Requirements
- Node.js 18+
- Python 3.9+
- yt-dlp installed globally:

```bash
pip install -U yt-dlp
```

## Run locally

```bash
npm install
npm run dev:all
```

Open the Vite URL shown in the terminal, usually `http://localhost:5173`.

The backend runs at `http://localhost:8787` and saves files to `downloads/`.

## Vercel hosting
Vercel is good for hosting the React frontend, but heavy video downloads should run on your own backend/VPS/local machine because serverless functions have time, storage, and binary restrictions.

### Deploy the UI to Vercel
1. Push this project to GitHub.
2. In Vercel, import the repo.
3. Add an environment variable:
   - `VITE_API_BASE=https://your-backend-domain.com`
4. Deploy.

### Backend hosting options
Use a VPS, Render, Railway, Fly.io, or your own computer with port forwarding. Start the backend with:

```bash
npm run server
```

## Features
- Individual YouTube video download
- Channel/profile Shorts queueing with `profile/shorts`
- Quality options: best, 1080p max, 720p max, audio-only MP3
- Modern responsive UI
