# PITSTOP — Interactive Crash Simulation

Interactive, branching simulation of the PITSTOP helmet-mounted crash detector.
**Detect → Verify → Respond.** Follows `reference/PITSTOP_MASTER_INTERACTIVE_FLOW_A-Z.docx`.

Live:
- Computer (keyboard): https://flwaddt.github.io/pitstop-simulation/
- Phone (touch): https://flwaddt.github.io/pitstop-simulation/mobile/

Both are built from the same code (`npm run build` makes `dist/` and `dist/mobile/`).
Opening one on the wrong device shows a link to the other.

## Flow

```
INTRO title screen [START SIMULATION] → UI 1 system check, then the player presses [START SIMULATION] → SCENE 1 normal riding → RIDE (playable) → SCENE 2 crash → LOADING (Win98 dialog)
→ SCENE 3 PITSTOP → Bluetooth → Phone → SCENE 4 phone shows "ARE YOU OK?" ─CUT→ UI 3
UI 3 (10 → 0 countdown, 0.8 s per number)
 ├─ I'M OK ──────────────→ UI 4 STATUS VERIFIED → back to SCENE 1
 └─ NO RESPONSE / 0 → silence · low hit · BEEP—BEEP → UI 5 NO RESPONSE
      → UI 6 ALERT SENT (Contact + Monitor at once) → UI 7 EMERGENCY CONTACT
      → UI 8 MONITOR ALERT → CALL RIDER (Monitor calls the rider back — no answer, ✕)
      → UI 9 CONTACTING EMERGENCY SERVICE (Monitor → service)
      → UI 10 EMERGENCY SERVICE RESPONSE → FINDING NEAREST HOSPITAL → UI 11 SIMULATION COMPLETE → REPLAY
```

After NO RESPONSE every screen moves on by itself (2.25–4.25 s each, `CONFIG.autoSeconds`),
like signals arriving; buttons on those screens press themselves.

PITSTOP never calls 115 and has no GPS/SIM: the phone sends the alert and live location,
and the Monitor contacts the emergency service.

## Run / build

```bash
npm install
npm run dev           # local dev
npm run build         # dist/ — deployed to GitHub Pages by .github/workflows/deploy.yml
npm run build:single  # dist-single/ — one index.html (JS, CSS, fonts inlined) + assets/
```

Fonts (Press Start 2P, VT323) are bundled, so the site works offline once loaded.

## The ride game (RIDE)

A top-down endless runner in the spirit of the Chrome Dino game (`src/screens/Ride.jsx`):

- **Level select** at the start: EASY / MEDIUM / HARD (◀ ▶ + SPACE, or tap). The ride then
  escalates EASY → MEDIUM → HARD; the **finish line** waits at the end of HARD, with a progress
  bar and flag at the top of the screen.
- Speed rises by itself; obstacles come in clusters (cones, potholes, barriers), "walls" across
  the road always leave a gap, zig-zagging riders appear from MEDIUM, a reckless rider comes at
  you (dodgeable), night falls every 300 points.
- Score with a blip every 100 points and a best score (HI, kept in the browser).
- Touching anything is **GAME OVER**; reaching the flag is **FINISH! YOU WIN**. Both show the
  score, HI and attempt number: SPACE = try again on the same level, ENTER (or 3 s) = continue
  to the crash scene.
- Level settings live in `LEVELS` at the top of `Ride.jsx` (length, speed, spawn rate, walls,
  rider, cluster size).

## Change things — `src/data/assets.js`

- **Videos:** `ASSETS.video.*` → files in `public/assets/video/`.
- **Loading step:** Windows-style dialog drawn in HTML, `CONFIG.loadingSeconds`.
- **Speed:** `CONFIG.videoSpeed` (2 = scenes play twice as fast; a state can set its own `speed`).
- **Countdown:** counts 10 → 0; `countdownStepMs` sets how long each number stays (800 ms now; 1000 ms → a real 10 s).
- **Timings:** countdown, `autoSeconds` for UI 5–11.
- **Ride:** `CONFIG.includeRide = false` removes the playable segment.
- **Sound:** every cue has a built-in retro synth fallback. Put a file in `public/assets/audio/`
  and set its path in `ASSETS.audio` to replace one. `ASSETS.audio.music` loops under the UI
  screens only — use music you have the rights to publish.
- **UI 2** is not in the master state machine; `CONFIG.includeUI2 = true` shows it after Scene 3.

States and transitions: `src/data/states.js`. Screens: `src/screens/`. Window frame,
pixel icons, map and countdown ring: `src/components/`. Styles: `src/styles/`.

`scene-02-crash.mp4` had stray "LEFT → LEFT / RIGHT → LEFT" text in its first 4 seconds;
it was blurred out of the road surface. The clean clip is the one in `public/assets/video/`.

## Phones

The `/mobile/` version is made for phones and tablets: tap **NEXT ▸** instead of Space,
tap the answer buttons on ARE YOU OK?, and use the on-screen ◀ ▲ ▼ ▶ pad in the ride
(pad under the right thumb, SKIP / START / RETRY under the left).
START goes fullscreen and locks landscape where the browser allows (Android). In portrait a
"rotate your phone" prompt appears; *PLAY UPRIGHT* dismisses it. The START tap also unlocks
video sound on iPhone.

## Controls (keyboard first)

| Key | What it does |
|---|---|
| **SPACE** | Next: start, skip a video, continue, replay |
| **W S / ▲ ▼** | Dodge up / down (RIDE) |
| **A / ◀, D / ▶** | Throttle (more points) / brake (RIDE); choose a level on the level select |
| **SPACE / ENTER** on GAME OVER | Try again / continue to the crash |
| **← / A, → / D** then **SPACE** | Choose I'M OK or NO RESPONSE (UI 3) |

Mouse works too. Top right: sound, fullscreen, restart. There are no on-screen captions, so the
player discovers the system by playing.
