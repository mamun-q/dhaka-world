# ঢাকা ওয়ার্ল্ড (Dhaka World) — v4.3

A free, mobile-first, browser-based 3D open-world multiplayer game set in a
low-poly Dhaka neighborhood. Players spawn in a central park/plaza, walk (or
ride their own rickshaw) around together in real time, chat, send emotes and
ring rickshaw bells — and now also collect coins, run food-delivery missions
and get teased by the locals. No signup: pick a name and a color and play.
All UI is in Bangla.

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
counter, and chat/emotes/bells flow both ways. If the Realtime connection
fails, the game no longer locks you out: it drops into **offline roam** (solo
mode) and keeps retrying in the background.

## Files

- `index.html` — the whole game (HTML + CSS + JS in one file, ~180 KB).
- `vendor/three.module.js` — Three.js r160, **vendored**.
- `vendor/supabase.js` — supabase-js v2 UMD, **vendored**.

There are **zero external dependencies**: both libraries load from `./vendor/`,
so the game works even if every CDN is down.

## What v4.3 changed (character overhaul)

Limon's verdict on v4.2's people: "ক্যারেক্টার ডিটেইল করো" — the capsule
people were too plain. One builder (`makeCharacter`) now makes the player,
remote players and all NPC walkers:

- **A real little person:** canvas-textured cartoon face (eyes with
  pupils + sparkle, brows, nose, smile, blush) on a sphere patch that
  hugs the head, hair with a fringe (short / spiky / side-part variants,
  bun for women, a rare cap for some NPC men), neck, shirt with collar,
  chest pocket, hem and belt, two-segment arms (shirt sleeve + skin
  forearm and hand), two-segment legs, and shoes with light soles.
- **Backpack** in a complementary accent with pocket and shoulder
  straps — the follow camera mostly sees the back, so the back got the
  detail. Shirt colour = the player's chosen colour; pants, skin tone
  (3 Bangladeshi tones) and hair vary deterministically by player id,
  so a crowd never looks cloned and every client sees the same person.
- **NPC variety:** men in shirts, men in pastel panjabis (long torso,
  white collar + placket, pajama pants), women in flared dresses with a
  hair bun and a side bag instead of a backpack.
- **Animation:** knees bend on the swing-through, elbows stay softly
  bent, arms swing against the legs, the torso leans into motion and
  breathes at idle; the rickshaw pose seats the two-segment legs with
  hands forward. All rotations ease, so mounting never pops.
- **Performance discipline:** shared geometries/materials everywhere;
  torso+details, shin+shoe, backpack and hair are merged
  vertex-coloured geometry cached per tint — ~14 draw calls per person.
  Street scene measures ~90–100 calls / ~28k triangles; a wide park
  panorama with several characters in frame ~180 calls / ~33k.

## What v4.1 changed (smaller map, graphics first)

Limon's direction after v4: "ম্যাপ অল্প করে গ্র্যাফিক্সে মন দাও আগে" — shrink
the map, spend the effort on graphics. The feature set is unchanged; the
world and the visuals were reworked:

- **Smaller, denser world:** the playable area shrank from 240×240 m to
  **120×120 m** (3×3 blocks around the central park/plaza). Every landmark
  survived — mosque (west), school (east), কাঁচাবাজার (north-east row), the
  6 shops, bus stop, tea stall — but everything is a short walk from
  everything else, and a decorative ring of silhouette towers + tree blobs
  outside the fence keeps the horizon from looking cut off. Traffic loops,
  NPC strolls, coin spots, delivery destinations, place-label zones and the
  minimap were all rescaled to the new roads; fog moved closer and softer
  (38–108 m) and the follow camera sits a little nearer (7.5 m) so the
  detail reads on a phone screen.
- **Brighter, more cheerful light:** exposure up to 1.22, a richer blue sky
  gradient, warmer sun (v4's lab shots looked dark/murky).
- **Real facades:** buildings now wear painted canvas facades (512×1024,
  3 variants) — framed windows with depth shading, curtains, drawn AC
  units, sills, a painted ground-floor shop band, very subtle weathering —
  plus geometry relief: cornice strips, corner pilasters and railed
  balconies via the same instancing. The dusk emissive swap uses a
  window-for-window matching lit texture, so the new facades glow
  correctly at সন্ধ্যা.
- **Ground & nature richness:** grass-noise texture in the park, dirt paths
  to the pond, asphalt noise + brighter markings, sidewalk tile texture,
  striped awning meshes on every shop and bazaar stall, fuller 3-blob
  trees, 170 flowers, and a pond with a rotating shimmer disc, a gentle
  emissive pulse and lily pads.
- **Juice:** pooled particle bursts (no per-frame allocation) — coin
  sparkle on pickup, confetti at a completed delivery, a dust puff when a
  jump lands.
- **Performance after the graphics pass:** measured in headless Chrome
  (day, street level): **101–106 draw calls / ~27 k triangles** — inside
  the <130 calls / <60 k tris budget, roughly level with v4 despite the
  richer textures, because the smaller map needs fewer buildings.

## What v4 changed (the quality rebuild)

Limon's verdict on v3 was "সব সমস্যা" — looks, controls, lag, boredom. v4
attacks all four:

- **Looks:** ACES filmic tone mapping + sRGB output, a gradient sky dome with
  a visible sun, warmer hemisphere light, richer building facades (pastel +
  brick tints via per-instance color, per-window brightness noise, ground-
  floor shop bands, parapet slabs), roads with edge lines + centre dashes,
  raised sidewalks, and a denser city (~55–68 buildings, with a taller
  south-east "downtown" quadrant). Dusk mode retints the sky dome and moves
  the sun, on top of the v3 lamp/window glow.
- **Controls:** the joystick is now **floating** — a 120 px base appears
  wherever your left thumb lands. The camera **auto-follows**: it trails
  behind your avatar and eases back behind your heading ~2.5 s after any
  manual drag. Movement has acceleration/deceleration smoothing and the
  avatar turns with an angle lerp (no snapping). Jump is 72 px, every touch
  target is ≥56 px.
- **Performance:** static geometry is aggressively batched — hundreds of
  decorative meshes are merged into a few vertex-colored meshes
  (`GeomBatch`), buildings/props are `InstancedMesh`es (walls, roofs, water
  tanks, AC units, balconies), all traffic wheels share ONE InstancedMesh,
  and lamp halos are a single `THREE.Points`. Measured in headless Chrome
  (day, street level): **98 draw calls / ~30 k triangles**. Pixel ratio is
  capped at 1.25 on touch devices (1.5 elsewhere) and the FPS guard steps
  it down *and back up* between 1.0–cap. Minimap redraws at 4 Hz, nature
  updates at ~30 Hz, and the frame loop reuses temp vectors.
- **Gameplay:** coins + delivery missions + NPC chatter (below).

## What's in the world

- Low-poly city on a 120×120 m grid: roads with edge lines and dashed
  centre lines, ~55–68 buildings (some with rooftop water tanks, a few
  under construction with bamboo scaffolding), shop signboards in Bangla
  (চায়ের দোকান, ফুচকা মামা, রিকশা গ্যারেজ, বইঘর…), two tree types, lamp posts,
  drifting clouds, and a park with a pond, benches, flowers and a circular
  planter at the plaza centre.
- A big welcome arch ("ঢাকা ওয়ার্ল্ডে স্বাগতম") at spawn, three Bangla
  billboards (ফুচকা মামা, পড়াশোনা, আড্ডাBook), a bus stop shelter, a tea stall
  with umbrella, dustbins, and parked decorative rickshaws.
- **Landmarks:** a white **জামে মসজিদ** with dome, two minarets and a golden
  crescent (west side); **ঢাকা ওয়ার্ল্ড স্কুল**, a two-storey school with a
  Bangladesh flag rippling on its pole (east side); and a **কাঁচাবাজার** row
  (north-east) — four stalls with striped awnings and piles of oranges,
  bananas, leafy greens and tomatoes.
- **Street dressing:** zebra crossings at four intersections, two speed
  breakers, electric poles with sagging wires (one merged LineSegments),
  festoon bunting across two streets, a poster-covered notice wall in the
  park, manhole covers, glossy puddles, hanging shop signboards, AC outdoor
  units and balcony ledges.
- **Living traffic (local, not networked):** 6 vehicles — buses, cars and
  CNG auto-rickshaws — drive fixed loops around the road grid. The
  inner-loop bus pauses at the bus stop, and every vehicle brakes if you
  stand in front of it — brake lights flare and, if your sound is on, it
  honks at you (at most once per 5 s per vehicle).
- **NPC pedestrians (local, not networked):** 9 walkers stroll the park and
  sidewalks. Walk within 2.5 m and they sometimes crack a Bangla one-liner
  in a speech bubble ("চা খাবেন? ☕", "বাজারে ইলিশ উঠেছে!", …) — each NPC
  has a ~20 s cooldown.
- **Nature:** five birds circle and flap above the park, butterflies wander
  the flower beds, two ducks drift around the pond with expanding ripple
  rings.

## Gameplay

- **Coins 🪙:** 40 glowing gold coins spin and bob at fun spots (park
  paths, bazaar front, sidewalks, along roads). Walk or ride over one to
  collect it: +1, a little "+১" float, a synth pickup blip (sound on), and
  the coin respawns somewhere new after 10 s. Your total shows top-left
  and persists in `localStorage` (`dw-coins`).
- **Delivery missions 📦:** stand near the ফুচকা মামা stall or the
  কাঁচাবাজার and tap **"📦 অর্ডার নাও"**. A golden light pillar + gold
  minimap dot marks a random doorstep across the city, with a live
  distance readout ("গন্তব্য: ৮৫ মিটার"). Deliver within 3 m for **+10
  coins**, a 🎉 emote and a praise toast. "বাদ দাও" cancels. One mission
  at a time; on foot or by rickshaw.
- **Animated avatars:** arms and legs with a procedural walk cycle driven
  by actual speed, idle breathing bob, a contrasting-color cap, and a
  bent-leg pedalling pose while riding. Rickshaw wheels and pedal cranks
  turn with the distance rolled; the canopy wears colorful rickshaw art
  with "ঢাকা" painted on the back panel.
- **Your own rickshaw:** tap "রিকশা ডাকো" (HUD or the start card) and a
  rickshaw in your color appears beside you. Walk up and tap "রিকশায় ওঠো"
  to ride at ~2.2× speed (camera sits higher/farther); "নামো" parks it
  where you stop. Everyone else sees your rickshaw — under you while
  riding, parked where you left it.
- **Rickshaw bell:** the 🔔 button (or the B key) plays a synthesized
  WebAudio bell — no audio files. Nearby players (within ~30 m) hear a
  softer ding. Bell playback is gated by the sound toggle; the broadcast
  still always goes out.
- **Day / dusk:** the "🌇 সন্ধ্যা" button blends the world into golden
  hour over ~2 s — warm sky and fog, low orange sun, lamp posts and
  vehicle headlights glowing, building windows lighting up. "☀️ দিন"
  brings the day back. Local only, not networked.
- **Sound:** the 🔊/🔇 button (default **off**) starts a soft synthesized
  city hum, distant horns every 8–20 s, and gentle bird chirps while you
  are inside the park. Traffic horns, bells and coin blips also only play
  when your sound is on.
- **Place labels:** entering the park, plaza, bazaar, school or mosque
  area pops a small fading label at the top (🌳 পার্ক, 🧺 কাঁচাবাজার,
  🏫 স্কুল, 🕌 জামে মসজিদ, 🏛️ প্লাজা) — per-zone 20 s cooldown.
- **Landscape-only on phones:** on phone-like devices (touch, small
  screen) held upright, a full-screen overlay asks you to rotate —
  "ফোনটা আড়ে করে ধরো" — and blocks input until you do. Tablets and
  desktops are never blocked. A compact HUD/start-card layout applies to
  short landscape screens.
- **Emotes:** 👋 😂 ❤️ 🎉 😮 above the chat bar pop big over your avatar
  for ~2.5 s, for you and for everyone who can see you.
- **Meme voices (v4.4):** the "😂 মিম" pill opens a panel of 24 famous-style
  Bangla **cinema** funny dialogues ("খেলা হবে!", "তুমি জানো আমি কে?",
  "টাকা কই? টাকা দে!" …). Each line carries its own TTS pitch — deep
  villain tones (0.8) for the threats, squeaky panic (1.25) for "ও মা গো!" —
  and the deep ones are spoken a touch slower (rate 0.98). Tapping one pops
  it in a speech bubble over your avatar and speaks it with the phone's own
  Bangla TTS (`speechSynthesis`, no audio files) — and everyone within
  ~30 m sees the bubble and hears it too, each gated by their own sound
  toggle. NPCs also drop a meme line 40% of the time instead of a regular
  one-liner. Real voice output needs a Bangla TTS voice on the device;
  without one the bubbles still work.
- **Minimap:** top-right schematic of roads + park; you are the white dot
  with a facing tick, other players are colored dots, rickshaws are
  squares, and an active delivery destination is a gold dot. Tap it to
  enlarge, tap again to hide, again to restore. Updates at 4 Hz.
- **Player list:** tap "অনলাইনে: N জন" to see who is online (Esc closes).
- **Invite:** "বন্ধুদের ডাকো" uses the native share sheet when available,
  otherwise copies the live link to the clipboard.
- **Avatar colors:** 6 swatches on the start card; your color (saved in
  `localStorage` as `dw-color`, name as `dw-name`) tints your avatar, cap
  and rickshaw.

## Architecture

- **3D:** Three.js (vendored). Static world geometry is merged/instanced
  (see v4 notes above); collision is simple: world-bounds clamp +
  circle-vs-AABB push-out against building footprints.
- **Multiplayer + chat:** Supabase Realtime on the existing MeetBook
  project (`ouyuijpxhhvtnxnvavza`), publishable key in the frontend
  (public-safe). No database tables, no auth — guests only.
  - Channel: `dhaka-world-main`
  - **Presence** (key = per-tab UUID): who is online; drives the HUD
    counter and the player-list panel.

### Broadcast events

| Event   | Payload | Notes |
|---------|---------|-------|
| `pos`   | `{id, name, color, x, y, z, ry, moving, riding, hasRick, rx, rz, rry}` | ~8 Hz. `riding` = sender is on their rickshaw; `rx/rz/rry` = the sender's rickshaw transform (their own position while riding, the parked spot otherwise). Remote avatars are interpolated; while a sender rides, their avatar is rendered raised on the saddle. Avatars unseen for 6 s are removed (stale cleanup). |
| `chat`  | `{id, name, text, ts}` | Chat panel (last 8) + 4-second speech bubble over the sender. Rendered with `textContent` (XSS-safe), 200-char cap, 1 msg/sec per client, duplicates suppressed by `id:ts`. |
| `emote` | `{from, emoji}` | Big emoji pops over the sender's avatar for ~2.5 s. |
| `bell`  | `{from}` | Receivers play a soft bell only if the sender is within ~30 m **and** their sound toggle is on. |
| `meme`  | `{from, i}` | `i` = index into the shared `MEME_LINES` array (24 Bangla cinema meme dialogues, each stored as `[text, ttsPitch]`). Receivers show the line in a ~2.5 s bubble over the sender and speak it via Bangla TTS at that line's pitch only if the sender is within ~30 m **and** their sound toggle is on. Sender rate limit: 1 per 1.5 s. |

- **Controls:** mobile-first — left thumb anywhere = floating joystick,
  camera auto-follows (right-side drag orbits manually), "লাফ" button to
  jump. Desktop: WASD/arrows + mouse-drag camera + Space to jump + B for
  the bell.
- **Test hooks:** `window.__dw` exposes the renderer/scene/player and
  gameplay state for automated checks.

## Future ideas

- A full night mode beyond the dusk toggle
- Rickshaw passengers (hop on a friend's rickshaw)
- More neighborhoods (a river + bridge, a market street)
- Optional voice-style quick phrases ("চলো চা খাই!") as one-tap chat chips
