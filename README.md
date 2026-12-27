# Horizon Apex GT

A high-fidelity 3D coastal grand prix racing game built for the browser — featuring dynamic weather, live planar road reflections, sculpted sports cars, and a modular 4-wheel simcade physics engine.

---

## Tech Stack

- **Rendering & 3D:** [Three.js](https://threejs.org/) (`0.180.0`) with WebGL 2, custom GLSL shaders, ACES Filmic tone mapping, live `CubeCamera` car body reflections, and planar road/ocean reflection passes
- **Language:** [TypeScript](https://www.typescriptlang.org/) (`~5.9.3`)
- **Build & Tooling:** [Vite](https://vitejs.dev/) (`^7.2.4`), `meshoptimizer`, Draco GLTF decoding
- **Audio:** Procedural Web Audio API synthesizer (RPM & load-driven engine, gear-shift cues, tire squeal, wet spray hiss, surface rolling noise, wind)
- **Typography:** Barlow & Barlow Condensed (`@fontsource`)
- **Physics:** Custom fixed-timestep **120 Hz** SI-unit 4-wheel vehicle dynamics engine (Pacejka combined-slip tire model, independent spring-damper suspension, LSD differential, torque-curve drivetrain, ABS/TCS/ESC)
- **Verification:** Node.js + Vite SSR automated physics & full-lap regression suites

---

## Features

### Vehicles (4 Selectable Models)
- **Apex GT 07** — Balanced track-focused RWD GT
- **Vortex RS** — Agile lightweight RWD sports car
- **Monza V12** — High-speed, high-downforce V12 RWD hypercar
- **Stratos Evo** — High-traction AWD wedge roadster
- Live paint customization with **8 metallic-gloss color swatches**
- Real model-specific weight, torque, gearing, suspension, aero, and grip
- Interactive showroom with **auto-rotation, drag-to-orbit camera, and spinning wheels**

### Circuits (3 Unique Tracks)
- **Costa Sol** — 5.03 km coastal grand prix circuit with twin viaducts and marina
- **Miramar GP** — 3.92 km sweeping hills circuit
- **Aurelia Bay** — 4.35 km elevated ocean figure-8 viaduct interchange with twin white parabolic tied-arch bridges
- Selectable **1–9 lap** race length and **Time Trial** mode

### Weather, Lighting & Reflections
- Independent **Time of Day** (`Sunrise`, `Sunset`, `Night`) and **Weather** (`Clear`, `Rain`)
- Drifting storm clouds, stars/moon at night, dynamic rain streaks & road ripples, rear-tire wet spray & dry drift smoke
- Real planar wet-asphalt reflections and toggleable **headlights** with volumetric beams and road pools
- Deterministic surface-dependent tire grip (dry/damp/wet asphalt, standing water with aquaplaning, paint, kerbs, grass, gravel)

### Simcade Physics & Assists
- Modular 15-file physics architecture running at **120 Hz** with frame-rate-independent accumulation
- Progressive Pacejka tire grip, real countersteering lock, weight transfer, squat/dive/roll, and momentum-based collisions
- Three driving presets: **Casual** (full assists, W-only cruising supported), **Sport** (default balanced simcade), and **Expert** (no assists, manual gearbox)
- Individual toggles for **ABS**, **TCS**, **ESC**, **Steering Assist**, **Braking Assist**, and **Transmission** (`Auto` / `Manual`)
- Optional **F3 Developer Telemetry Overlay** (speed, RPM, gear, G-forces, yaw/slip angles, 4-wheel loads/slip/compression/surface, ABS/TCS/ESC badges)

---

## Controls

| Action | Keyboard | Gamepad |
| --- | --- | --- |
| Accelerate | `W` / `↑` | `RT` |
| Brake / Reverse | `S` / `↓` | `LT` |
| Steer | `A` `D` / `←` `→` | Left Stick / D-Pad |
| Handbrake | `Space` | `A` |
| Shift Down / Up *(Manual)* | `Q` / `Shift` | `LB` / `RB` |
| Change Camera | `C` | `Y` |
| Look Back | Hold `B` | `B` |
| Recover Car | `R` | `X` |
| Toggle Steering Assist | `T` | Start |
| Toggle Headlights | `E` | — |
| Cycle Time of Day | `L` | — |
| Toggle Rain | `K` | — |
| Telemetry Overlay | `F3` | — |
| Pause | `P` / `Esc` | — |
| Mute Sound | `M` | — |
| Fullscreen | `F` | — |
| Controls & Assists Menu | `H` | — |

---

## Author

Created by **Sourav Routh**
