# Third-Party Components — Dhaka World

This project's own code, artwork, text and designs are the original work of
Mamun Hossen Limon (see LICENSE). The third-party components below are the
property of their respective authors and are used under their licences.

| Component | Used for | Licence | Source |
|---|---|---|---|
| Three.js r160 (vendor/three.module.js) | 3D rendering engine for the game world | MIT (licence header inside the vendored file) | threejs.org — vendored copy in vendor/ |
| @supabase/supabase-js 2.120.0 UMD (vendor/supabase.js) | Client library for multiplayer (Realtime presence/broadcast) and chat | MIT — the vendored file itself carries no licence banner; licence is per the upstream package (the same library is recorded as MIT in MeetBook's package-lock.json) | jsDelivr copy of @supabase/supabase-js@2.120.0 — vendored copy in vendor/ |
| Supabase platform | Hosted backend service (Realtime channels on the MeetBook project) | Hosted service (not bundled code) | supabase.com |

Notes:
- Per the project README, both libraries are vendored deliberately so the
  game has zero external (CDN) dependencies.
- All 3D models, textures and sounds in the game are generated procedurally
  by the project's own code (canvas textures, WebAudio synthesis) — no
  third-party asset packs are used.

Filed 2026-12-06 (licence paperwork pass). Only components evidenced in this
project's own files (README.md, index.html, vendor/) are listed.
