# NASAFLIX — S44123 hosted copy

Static frontend (React/Vite build) extracted from nasa-tv.vercel.app and hosted on GitHub Pages under the S44123 account.

- Live: https://s44123.github.io/
- TMDB data: direct https://api.themoviedb.org/3 (key embedded in bundle, same as original build)
- Playback servers: static server list in assets/directStreams-422438ef.js + Worker /api/servers merge
- Subtitles + worker servers v1: https://nasaflix-api-s44123.ssif5635.workers.dev (original worker) — replacement Worker code is in the local NASAFLIX-S44123/backend-worker package (see delivery zip)
- Turnstile: disabled in this static build (sitekey emptied in SignIn chunk) because GitHub Pages cannot run the original /api/turnstile-verify serverless function. Google sign-in goes straight to Supabase OAuth. Replacement endpoint code is in backend-worker (worker route + turnstile-verify.vercel.mjs).
- Auth/chat/rooms v1: original Supabase project (constants in assets/index-c03fb85f.js) — replacement schema SQL is in NASAFLIX-S44123/supabase package

To move fully to your own backend: create your own Supabase project (run schema.sql) + deploy backend-worker to Cloudflare Workers, then replace the Supabase URL/anon-key and the worker URL in assets/index-c03fb85f.js, and set your owner email (search: ssif5635@gmail.com). Run ../make-it-yours.sh for the automated swap.
