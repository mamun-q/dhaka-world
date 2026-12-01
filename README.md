# ঢাকা ওয়ার্ল্ড (Dhaka World) — v3

A free, mobile-first, browser-based 3D open-world multiplayer game set in a
low-poly Dhaka neighborhood. Players spawn in a central park/plaza, walk (or
ride their own rickshaw) around together in real time, chat, send emotes and
ring rickshaw bells. No signup: pick a name and a color and play. All UI is
in Bangla.

**Live:** https://mamun-q.github.io/dhaka-world/

## Run it locally

Any static server works (no build step):

```bash
cd ~/workspace/dhaka-world
python3 -m http.server 8931
# open http://localhost:8931/
```

Then open the same URL in a second browser/tab with a different name to see
multiplayer: the second player appears in the world and in the "অনলাইনে: N জন"
counter, and chat/emotes/bells flow both ways.

## Files

- `index.html` — the whole game (HTML + CSS + JS in one file, ~126 KB).
- `vendor/three.module.js` — Three.js r160, **vendored**.
- `vendor/supabase.js` — supabase-js v2 UMD, **vendored**.

There are **zero external dependencies**: both libraries load from `./vendor/`,
so the game works even if every CDN is down. If the Realtime connection itself
fails, the game shows a friendly Bangla error with a retry button instead of a
blank screen, and if the connection drops mid-game it auto-reconnects with
backoff (1s → 16s, max 5 tries) while showing "আবার যুক্ত হচ্ছে...".

## What's in the world

- Low-poly city on a 240×240 m grid: roads with dashed lane markings,
  ~35 canvas-textured buildings (some with rooftop water tanks, a few under
  construction with bamboo scaffolding), shop signboards in Bangla
  (চায়ের দোকান, ফুচকা মামা, রিকশা গ্যারেজ, বইঘর…), two tree types, lamp posts,
  drifting clouds, and a park with a pond, benches, flowers and a circular
  planter at the plaza centre.
- A big welcome arch ("ঢাকা ওয়ার্ল্ডে স্বাগতম") at spawn, three Bangla
  billboards (ফুচকা মামা, পড়াশোনা, আড্ডাBook), a bus stop shelter, a tea stall
  with umbrella, dustbins, and parked decorative rickshaws.
- **Landmarks (v3):** a white **জামে মসজিদ** with dome, two minarets and a
  golden crescent (west side); **ঢাকা ওয়ার্ল্ড স্কুল**, a two-storey school
  with a Bangladesh flag rippling on its pole (east side); and a
  **কাঁচাবাজার** row (north-east) — four stalls with striped awnings and
  piles of oranges, bananas, leafy greens and tomatoes.
- **Street dressing (v3):** zebra crossings at four intersections, two
  speed breakers, electric poles with sagging wires, festoon bunting across
  two streets, a poster-covered notice wall in the park (সিনেমা, মেলা,
  ভর্তি চলছে…), manhole covers, glossy puddles, hanging shop signboards,
  AC outdoor units and balcony ledges on some buildings.
- **Living traffic (local, not networked):** 6 vehicles — buses, cars and CNG
  auto-rickshaws — drive fixed loops around the road grid, wheels turning.
  The inner-loop bus pauses at the bus stop, and every vehicle brakes if
  you stand in front of it — brake lights flare and, if your sound is on,
  it honks at you (at most once per 5 s per vehicle).
- **NPC pedestrians (local, not networked):** 9 walkers stroll the park and
  sidewalks with a bobbing walk cycle.
- **Nature (v3):** five birds circle and flap above the park, butterflies
  wander the flower beds, two ducks drift around the pond with expanding
  ripple rings.

## Features

- **Animated avatars (v3):** every avatar (yours and everyone else's) has
  arms and legs with a procedural walk cycle driven by actual movement
  speed, an idle breathing bob, a contrasting-color cap, and a bent-leg
  pedalling pose while riding. Rickshaw wheels and pedal cranks turn with
  the distance rolled; the canopy wears colorful rickshaw art with "ঢাকা"
  painted on the back panel.
- **Your own rickshaw:** tap "রিকশা ডাকো" (HUD or the start card) and a
  rickshaw in your color appears beside you. Walk up and tap "রিকশায় ওঠো" to
  ride at ~2.2× speed (camera sits higher/farther); "নামো" parks it where you
  stop. Everyone else sees your rickshaw — under you while riding, parked
  where you left it.
- **Rickshaw bell:** the 🔔 button (or the B key) plays a synthesized WebAudio
  bell — no audio files. Nearby players (within ~30 m) hear a softer ding.
  Bell playback is gated by the sound toggle (below); the broadcast still
  always goes out.
- **Day / dusk (v3):** the "🌇 সন্ধ্যা" button blends the world into
  golden hour over ~2 s — warm sky and fog, low orange sun, lamp posts and
  vehicle headlights glowing, building windows lighting up. "☀️ দিন"
  brings the day back. Local only, not networked.
- **Sound (v3):** the 🔊/🔇 button (default **off**) starts a soft
  synthesized city hum, distant horns every 8–20 s, and gentle bird chirps
  while you are inside the park. Traffic horns and bells also only play
  when your sound is on.
- **Place labels (v3):** entering the park, plaza, bazaar, school or mosque
  area pops a small fading label at the top (🌳 পার্ক, 🧺 কাঁচাবাজার,
  🏫 স্কুল, 🕌 জামে মসজিদ, 🏛️ প্লাজা) — per-zone 20 s cooldown.
- **Landscape-only on phones (v3):** on phone-like devices (touch, small
  screen) held upright, a full-screen overlay asks you to rotate —
  "ফোনটা আড়ে করে ধরো" — and blocks input until you do. Tablets and
  desktops are never blocked. A compact HUD/start-card layout applies to
  short landscape screens.
- **Emotes:** 👋 😂 ❤️ 🎉 😮 above the chat bar pop big over your avatar for
  ~2.5 s, for you and for everyone who can see you.
- **Minimap:** top-right schematic of roads + park; you are the white dot
  with a facing tick, other players are colored dots, rickshaws are squares.
  Tap it to enlarge, tap again to hide, again to restore. Updates ~5 Hz.
- **Player list:** tap "অনলাইনে: N জন" to see who is online (Esc closes).
- **Invite:** "বন্ধুদের ডাকো" uses the native share sheet when available,
  otherwise copies the live link to the clipboard.
- **Avatar colors:** 6 swatches on the start card; your color (saved in
  `localStorage` as `dw-color`, name as `dw-name`) tints your avatar, cap
  and rickshaw.
- **Performance guard:** pixel ratio starts capped at 1.5; if the average FPS
  stays under 24 for 5 s it silently steps down to 1.25, then 1.0. No shadow
  maps — a cheap fake blob shadow sits under each avatar.

## Architecture

- **3D:** Three.js (vendored). Fog + capped pixel ratio keep it smooth on
  cheap phones. Collision is simple: world-bounds clamp + circle-vs-AABB
  push-out against building footprints.
- **Multiplayer + chat:** Supabase Realtime on the existing MeetBook project
  (`ouyuijpxhhvtnxnvavza`), publishable key in the frontend (public-safe).
  No database tables, no auth — guests only.
  - Channel: `dhaka-world-main`
  - **Presence** (key = per-tab UUID): who is online; drives the HUD counter
    and the player-list panel.

### Broadcast events

| Event   | Payload | Notes |
|---------|---------|-------|
| `pos`   | `{id, name, color, x, y, z, ry, moving, riding, hasRick, rx, rz, rry}` | ~8 Hz. `riding` = sender is on their rickshaw; `rx/rz/rry` = the sender's rickshaw transform (their own position while riding, the parked spot otherwise). Remote avatars are interpolated; while a sender rides, their avatar is rendered raised on the saddle. Avatars unseen for 6 s are removed (stale cleanup). |
| `chat`  | `{id, name, text, ts}` | Chat panel (last 8) + 4-second speech bubble over the sender. Rendered with `textContent` (XSS-safe), 200-char cap, 1 msg/sec per client, duplicates suppressed by `id:ts`. |
| `emote` | `{from, emoji}` | Big emoji pops over the sender's avatar for ~2.5 s. |
| `bell`  | `{from}` | Receivers play a soft bell only if the sender is within ~30 m **and** their sound toggle is on. |

- **Controls:** mobile-first — left virtual joystick to move, drag anywhere
  else to orbit the camera, "লাফ" button to jump. Desktop: WASD/arrows +
  mouse-drag camera + Space to jump + B for the bell.

## Future ideas

- A full night mode beyond the dusk toggle
- Rickshaw passengers (hop on a friend's rickshaw)
- More neighborhoods (a river + bridge, a market street)
- Optional voice-style quick phrases ("চলো চা খাই!") as one-tap chat chips
