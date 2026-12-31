# শেষ সূত্র: লেভেল ১ (Shesh Shutro)

A 3D Bangla detective investigation game built as a pure static web app with **Three.js (r128)**. Explore a bustling campus and city, delegate investigation tasks to your team of three juniors, drive across town while obeying traffic laws, collect clues, question suspects, handle timed side cases, and accuse the laptop thief within 24 in-game hours.

---

## Features

- **3D Open-World Campus & City:** Detective Office (3 floors), Hall campus (4 floors), garages, canteen, school, market, bus stops, foot overbridges, procedural town buildings with parallax windows, wind-animated trees, grass, birds, and helicopter.
- **PBR Materials & Seamless WebP Textures:** Lightweight, tileable 512×512 WebP textures (`assets/textures/`, ~82 KB total) for asphalt, concrete, campus walls, wood, grass, and roof tiles with automatic procedural canvas fallback.
- **Dynamic Day–Night Cycle:** Smooth transitions from Morning → Noon → Sunset → Night → Dawn synced to in-game time (`08:00` to next-day `08:00`), complete with sky dome shaders, `FogExp2`, emissive windows, streetlamp glow, car headlights/taillights, reactive brake lights, and drifting night fireflies.
- **Investigation & Team Delegation:**
  - Delegate 4 specialized tasks (interrogation, room search, rooftop check, WiFi logs) to 3 juniors who physically walk and drive across the map.
  - Verify raw junior reports at your cabin desk through multiple-choice deductions.
  - Collect clues personally, confront suspects with evidence, and solve 3 timed emergency side cases.
  - Persistent progress and high score saved locally in `localStorage` (`ss1`, `ss1score`).
- **Graphics Quality Presets:** Toggle `HD` / `MD` / `LO` (saved in `ss1_gfx`, auto-defaults to `MD` on mobile) controlling pixel ratio, shadows, grass density, fireflies, and 2-pass DoF/outline post-processing.
- **Modern Detective HUD & Audio:** Dark translucent glassmorphism UI with `Hind Siliguri` Bangla typography, crisp 2D radar minimap with directional player arrow, live status bar, junior status pills, and synthesized Web Audio API sound effects with a mute toggle (`ss1_mute`).

---

## Controls

| Action | Desktop | Mobile / Touch |
| :--- | :--- | :--- |
| Move on foot | `WASD` / Arrow Keys / Click ground | Virtual joystick |
| Interact / Enter-Exit car | `E` | Context action button |
| Drive (Accelerate / Brake) | `W`/`S`, Arrows, `Space` (brake) | Gas & Brake pedals |
| Steer | `A`/`D`, Arrows | `◀` / `▶` buttons |
| Shift gear (when driving) | `Z` (down) / `X` (up) | Automatic |
| Orbit camera / Zoom | Drag mouse / Scroll wheel | Drag / Pinch-to-zoom |
| Camera mode | `ক্যামেরা` button (5 views) | `ক্যামেরা` button |

---

## Repository Structure

```text
.
├── index.html                  # Single-file app (HTML, CSS, Three.js scene, logic & UI)
├── assets/
│   └── textures/               # Seamless 512x512 WebP PBR textures (~82 KB total)
│       ├── asphalt.webp
│       ├── concrete.webp
│       ├── grass.webp
│       ├── roof.webp
│       ├── wall.webp
│       └── wood.webp
├── LICENSE                     # MIT License
└── README.md
```

---

## Running Locally

No build step, npm, or bundler is required. Serve the directory with any static HTTP server (so relative `./assets/textures/*.webp` paths load properly):

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765` in your browser.

---

## Deployment (Vercel)

Because this project is pure static HTML/CSS/JS with zero build configuration:
1. Import the repository into Vercel.
2. Leave **Build Command** empty and **Output Directory** as `.` (default).
3. Deploy — `index.html` and `assets/textures/` are served directly.

---

## Credits & License

Originally developed by **MD. Sabbir Ahmed**.  
Released under the [MIT License](LICENSE).
