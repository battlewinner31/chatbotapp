# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

Repository overview
- Backend API located in api/ (Node + TypeScript, Express). Provides aviation-weather aggregation and an optional LLM-powered chat endpoint.
- Root README.md (project title). No tests configured.

Commands (Windows PowerShell)
- First-time setup:
  - cd api
  - npm install
  - Copy .env.example to .env and adjust as needed
- Dev server (auto-reload):
  - npm run dev
- Build and start:
  - npm run build
  - npm start
- Environment variables (set before running):
  - PORT (default 8787)
  - WEATHER_CACHE_TTL_MIN (minutes; default 30)
  - WEATHER_CACHE_DIR (optional absolute path)
  - OPENAI_API_KEY (optional; enables /api/chat online mode)
  - OPENAI_API_BASE (optional; default https://api.openai.com/v1)
  - OPENAI_MODEL (optional; default gpt-4o-mini)
- Tests: Not configured

High-level architecture
- HTTP API (Express):
  - /api/weather/metar, /taf, /sigmet, /airmet, /pirep: Wrap NOAA ADDS Text Data Server. METAR/TAF are decoded; others forwarded as structured JSON.
  - /api/weather/summary: Rule-based, human-readable briefing for a route (from ICAO → to ICAO) using latest METAR/TAF and counts of SIGMET/AIRMET.
  - /api/chat: If OPENAI_API_KEY is set, routes message to an OpenAI-compatible chat API. If unavailable, falls back to the rule-based summary when the message contains two ICAO codes (e.g., "VIDP to EGLL").
- Caching and offline behavior:
  - Successful responses are cached to api/.cache (or WEATHER_CACHE_DIR). When upstream is unavailable, cached responses are served within TTL.
- Implementation notes:
  - HTTP uses undici; schema validation with zod; METAR/TAF decoding via metar-taf-parser.
  - No frontend in this repo. Endpoints are consumable by any UI.

Important docs
- api/README.md summarizes endpoints, setup, and environment usage.
