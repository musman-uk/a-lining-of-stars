# RECORD

## 1. Design Style

### Tone & Experience
- Calm, meditative, and endless; no win states, fail states, or timer pressure  
- Slow reward through pacing: stars appear gradually so each arrival feels meaningful  
- Ephemeral creation—constellation lines shimmer briefly and fade, encouraging continuous play  
- Focused on relaxation, quiet creativity, and visual simplicity  

### Visual & Audio Direction
- Deep night sky backdrop (`1280×720` landscape) populated by warm‑white twinkling stars  
- Subtle motion and juice: smooth star fade‑ins, selection pop scaling, phase‑offset sine twinkling, and glowing line flicker  
- Soft white and pale‑blue line segments that shimmer before dissolving back into the sky  
- Minimal, unobtrusive audio cues planned to accompany star selection and connection  

### Interaction Model
- Single primary sky scene with a base gameplay layer and a UI layer reserved for subtle HUD elements  
- One‑verb input compatible with both mouse and touch: tap/click a star to select, tap/click another to connect, or tap the same star to deselect  
- Up to 10 stars populate the sky at spaced intervals (10–15 seconds), keeping the canvas uncluttered  
- Open‑ended session with no forced ending; players leave whenever they feel rested  

---

## 2. Development Process

### Repository Layout
- `game/` for scenes and logic  
- `assets/` for sprites, audio, and visual elements  
- `export/` for builds  
- `docs/` for internal notes and supporting files  

### Workflow Principles
- Slow, deliberate development pace  
- Tone and atmosphere take precedence over feature count  
- Early mechanics validated before expanding scope  
- All additions must preserve the quiet, observational nature of the project  

### Core Systems
- Timed star spawning (`10–15s` intervals up to a 10‑star cap) with randomised resting scales (`0.12–0.45`) and unique instance IDs  
- Phase‑offset sine wave opacity twinkling (`twinkleClock`) and `1.6×` ease‑out selection tweening  
- Dynamic constellation line placement (`LineSeg`) calculating distance, midpoint, and angle between selected stars  
- Ephemeral line lifecycle (`0–3s` shimmer flicker, `3–5s` linear fade‑out, deletion at `5s`) and session line counter (`LinesMade`)  

---

## 3. Milestones

### Initial Setup
- Repository structure created  
- Minimal `.gitignore` added  
- Base folders for scenes, assets, and documentation established  
- Emotional tone, design principles, and night‑sky concept defined  

### Early Implementation
- Implemented timed star spawning, fade‑in tweens, and phase‑offset twinkling  
- Built two‑star selection state machine and dynamic constellation line rendering  
- Tuned line shimmer and fade‑out lifecycles  
- Validated pointer and touch responsiveness across `1280×720` linear scaling  

### Documentation
- Initial design notes and tuning parameters compiled  
- Development log started  
- Roadmap drafted to guide early versions  

---

## 4. Version History

### Unreleased
- Created project structure and placeholders  
- Added early design constraints, timing values, and tone definitions  
- Implemented core star spawning, twinkling, selection scaling, and ephemeral line drawing  
- Established slow, intentional workflow principles  

(Versioning begins at first playable prototype.)

---

## 5. Roadmap

### v0.1.0 — Prototype
- Stabilise star spawn pacing, selection state handling, and line lifecycle cleanup  
- Add subtle HUD indicators for lines made and stars shown on the UI layer  
- Introduce gentle ambient audio and soft plink cues on selection and connection  
- Prepare first exportable build  

### v0.2.0 — Atmosphere Pass
- Refine star glow shaders, background depth, and occasional ambient shooting stars  
- Tune line shimmer curves and selection feedback across desktop and mobile screens  
- Add minimal menu/audio toggle controls without disrupting sky immersion  

### v1.0.0 — First Release
- Finalise core endless sandbox loop and visual polish  
- Ensure smooth 60fps performance and clean object lifecycle management  
- Document final architecture and constraints
