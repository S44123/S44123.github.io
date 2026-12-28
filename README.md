# NASAFLIX — S44123 hosted copy

Static frontend (React/Vite build) extracted from nasa-tv.vercel.app and hosted on GitHub Pages under the S44123 account.

- Live: https://s44123.github.io/
- Backend Worker (owner's own Cloudflare account): https://nasaflix-api-s44123.ssif5635.workers.dev
  - TMDB proxy, playback servers merge, subtitles, health, turnstile endpoint — deployed 2026-12-28 (worker.js in the local NASAFLIX-S44123/backend-worker package)
- Playback servers fallback: static list in assets/directStreams-422438ef.js
- Owner admin email: ssif5635@gmail.com
- Turnstile: disabled in this static build (sitekey emptied) because GitHub Pages cannot run a serverless verify endpoint; replacement endpoint code is in backend-worker.
- Auth/chat/rooms: owner's own Supabase project `nyjjwbjhnzntiotsfsfn` (schema applied + verified 2026-12-28, Site URL + redirect allowlist set to https://s44123.github.io/**). Email login works now; Google provider pending the owner's Google OAuth client (see SETUP-GOOGLE.md in the local package: redirect URI https://nyjjwbjhnzntiotsfsfn.supabase.co/auth/v1/callback).
