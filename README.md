# NASAFLIX — S44123 hosted copy

Static frontend (React/Vite build) extracted from nasa-tv.vercel.app and hosted on GitHub Pages under the S44123 account.

- Live: https://s44123.github.io/
- Backend Worker (owner's own Cloudflare account): https://nasaflix-api-s44123.ssif5635.workers.dev
  - TMDB proxy, playback servers merge, subtitles, health, turnstile endpoint — deployed 2026-12-28 (worker.js in the local NASAFLIX-S44123/backend-worker package)
- Playback servers fallback: static list in assets/directStreams-422438ef.js
- Owner admin email: ssif5635@gmail.com
- Turnstile: disabled in this static build (sitekey emptied) because GitHub Pages cannot run a serverless verify endpoint; replacement endpoint code is in backend-worker.
- Auth/chat/rooms: still the original Supabase project in v1 — replacement schema (with owner email already set) is in the local NASAFLIX-S44123/supabase package. See SETUP-GOOGLE.md there to finish your own Supabase + Google login.
