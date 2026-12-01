# ঢাকা ওয়ার্ল্ড (Dhaka World) — v1

A free, mobile-first, browser-based 3D open-world multiplayer game set in a
low-poly Dhaka neighborhood. Players spawn in a central park/plaza, walk around
together in real time, and chat — messages also appear as speech bubbles above
avatars. No signup: type a name and play. All UI is in Bangla.

## Run it locally

Any static server works (no build step):

```bash
cd ~/workspace/dhaka-world
python3 -m http.server 8931
# open http://localhost:8931/
```

Then open the same URL in a second browser/tab with a different name to see
multiplayer: the second player appears in the world and in the "অনলাইনে: N জন"
counter, and chat flows both ways.

## Files

- `index.html` — the whole game (HTML + CSS + JS in one file).
- `vendor/three.module.js` — Three.js r160, **vendored** (downloaded from
  jsDelivr), so the 3D engine works even if the CDN is down.
- The only CDN dependency left is supabase-js v2 (loaded via script tag);
  if it fails to load, the game shows a friendly Bangla error with a retry
  button instead of a blank screen.

## Architecture

- **3D:** Three.js. Low-poly city on a 240×240 m grid: roads with dashed lane
  markings, ~35 canvas-textured buildings, shop signboards in Bangla
  (চায়ের দোকান, ফুচকা মামা, রিকশা গ্যারেজ, বইঘর…), trees, lamp posts, a park
  with a pond, and parked decorative rickshaws. No shadow maps — a cheap fake
  blob shadow sits under each avatar. Fog + capped pixel ratio (≤1.5) keep it
  smooth on cheap phones.
- **Multiplayer + chat:** Supabase Realtime on the existing MeetBook project
  (`ouyuijpxhhvtnxnvavza`), publishable key in the frontend (public-safe).
  No database tables, no auth — guests only.
  - Channel: `dhaka-world-main`
  - **Presence** (key = per-tab UUID): who is online; drives the HUD counter
    and roster cleanup.
  - **Broadcast `pos`** (~8 Hz): `{id, name, color, x, y, z, ry, moving}` —
    remote avatars are interpolated smoothly toward the latest position;
    avatars not seen for 6 s are removed (stale cleanup).
  - **Broadcast `chat`**: `{id, name, text, ts}` — shown in the chat panel
    and as a 4-second speech bubble over the sender. Messages are inserted
    with `textContent` (XSS-safe), capped at 200 chars, rate-limited to
    1 msg/sec per client.
- **Controls:** mobile-first — left virtual joystick to move, drag anywhere
  else to orbit the camera, "লাফ" button to jump. Desktop: WASD/arrows +
  mouse-drag camera + Space. Collision is simple: world-bounds clamp +
  circle-vs-AABB push-out against building footprints.

## v2 ideas

- Drivable rickshaws (hop in, pedal around, passengers)
- Day/night cycle with lamp glow at night
- Emotes / wave animation
- Minimap
- More neighborhoods (a river + bridge, a market street)
- Optional voice-style quick phrases ("চলো চা খাই!") as one-tap chat chips
