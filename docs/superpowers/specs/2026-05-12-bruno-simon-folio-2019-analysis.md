# Bruno Simon folio-2019 — Architecture Dissection & Portfolio Lessons

Date: 2026-05-12

## Purpose

Dissect the open-source portfolio site `brunosimon/folio-2019` (<https://github.com/brunosimon/folio-2019>) and extract actionable lessons for jevontimmons.com, mapped against the long-term vision defined in `CONTEXT.md` and `README.md`.

---

## 1. What It Is

Bruno Simon's 2019 portfolio is a **miniature drivable 3D world** rendered in a WebGL canvas. The user controls a small car through an isometric top-down scene. The world is divided into distinct "sections" — Intro, Projects, Crossroads, Information, and Playground — each at fixed world-space coordinates. Driving the car between sections reveals content, triggers interactions, and exposes easter eggs.

**Repo stats as of analysis:** 4.7k stars, 1k forks, 258 commits, ~93% JavaScript, ~4% GLSL, built with Vite.

**Live experience:** `bruno-simon.com`

### Stack

```
Core:        Three.js (0.164.1), Vite (5.x), JavaScript ES modules
Physics:     cannon.js (0.6.2)
Animation:   GSAP (3.12.5)
Post-FX:     Custom GLSL shaders (blur, glow, matcap, shadows)
Assets:      GLB 3D models, PNG matcap textures, PNG label textures
Audio:       Howler.js (2.2.4)
Debug:       dat.gui (dev-only, hidden behind #debug hash)
```

---

## 2. Architecture Breakdown

### 2.1 High-Level Structure

```
Application.js          — Orchestrator: owns time, sizes, renderer, camera, passes, world
├── Camera.js            — Isometric angle, zoom (scroll/pinch), pan (drag), orbit (debug)
├── Resources.js         — Asset preloader: GLB models, textures, matcaps; emits progress/ready
├── Passes/
│   ├── Blur.js          — Separable horizontal/vertical Gaussian blur
│   └── Glows.js         — Radial glow/vignette at configurable screen position
├── Utils/
│   ├── Sizes.js         — Viewport dimensions + resize event emitter
│   ├── Time.js          — requestAnimationFrame tick + delta time + event emitter
│   ├── Loader.js        — Generic asset loader wrapper
│   └── EventEmitter.js  — Custom pub/sub
├── Materials/
│   └── Shades.js        — Matcap-style ShaderMaterial factory with reveal-progress uniform
├── Geometries/          — Procedural geometry factories
└── World/
    ├── index.js         — World orchestrator: sections, physics, car, areas, tiles, walls
    ├── Sections/
    │   ├── IntroSection.js        — BRUNO SIMON title, arrow-key instructions, dikes
    │   ├── ProjectsSection.js     — Project boards, distinction trophies
    │   ├── CrossroadsSection.js   — Hub connecting main areas
    │   ├── InformationSection.js  — Contact info, baguette prop, social links
    │   └── PlaygroundSection.js   — Bowling, wigs, experimental physics toys
    ├── Areas.js          — Interaction zones: raycaster hover/click, car-enter detection
    ├── Area.js           — Single area: floor border, labels, enter/exit state machine
    ├── Car.js            — 3D car mesh with physics chassis, wheels, lights, sounds
    ├── Physics.js        — cannon.js world: car body, object bodies, force application
    ├── Objects.js        — 3D object registry: base/collision/shadow mesh triples
    ├── Controls.js       — Keyboard (WASD/arrows) + touch input → car forces
    ├── Tiles.js          — Floor tile placement along road segments
    ├── Walls.js          — Procedural brick-wall placement along section boundaries
    ├── Shadows.js        — Orthographic shadow map rendering
    ├── Zones.js          — Physics trigger zones for car detection
    ├── Sounds.js         — Engine hum, collisions, section-enter sounds via Howler
    ├── EasterEggs.js     — Konami code (wigs), bowling reset, hidden interactions
    └── Floor.js          — Infinite floor plane
```

### 2.2 Boot Sequence

```
index.js (entry)
  → new Application({ $canvas })
    → new Time()                   // RAF loop starts
    → new Sizes()                  // viewport measurement
    → new Resources()              // begins loading all assets
    → setRenderer()                // WebGLRenderer, Scene
    → setCamera()                  // PerspectiveCamera, isometric angle
    → setPasses()                  // EffectComposer + blur + glow
    → setWorld()                   // World constructor
      → setSounds()
      → setControls()
      → setFloor()
      → setAreas()                 // creates starting-screen area
      → setStartingScreen()        // loading progress bar → "click to start"
        → resources.on('progress') // updates loading bar fill
        → resources.on('ready')    // shows "START" label, activates area
        → area.on('interact')      // user clicks → call world.start()
          → setReveal()            // GSAP reveal sequence
          → setMaterials()         // matcap ShaderMaterials
          → setShadows()
          → setPhysics()           // cannon.js world + car body
          → setZones()
          → setObjects()           // populate world with 3D models
          → setCar()               // attach car mesh to physics body
          → setTiles()             // floor tiles along paths
          → setWalls()             // brick walls
          → setSections()          // all 5 sections at world coordinates
          → setEasterEggs()
    → setTitle()                   // Animated browser tab (🚗 car emoji)
    → setThreejsJourney()          // Promotional popup logic
```

### 2.3 Section World Coordinates

Each section lives at a fixed `(x, y)` position in world space. The car starts at `(0, 0)` (Intro section).

| Section | World Position | Content |
|---------|---------------|---------|
| Intro | `(0, 0)` | "BRUNO SIMON" 3D letters, "CREATIVE DEVELOPER" text, arrow-key props |
| Crossroads | `(0, -30)` | Hub connecting all other sections |
| Projects | `(30, -30)` | Project boards with floor textures, distinction trophies |
| Information | `(1.2, -55)` | Contact info labels, baguette prop, social links |
| Playground | `(-38, -34)` | Bowling pins/ball, wigs, physics sandbox |

---

## 3. Key Techniques — Detailed Analysis

### 3.1 Post-Processing Pipeline

Simon runs a lightweight EffectComposer with three custom passes:

```
RenderPass → HorizontalBlurPass → VerticalBlurPass → GlowsPass
```

**Blur:** A separable Gaussian blur. The horizontal pass blurs along X, the vertical pass along Y. Strength is uniform-controlled. Touch devices reduce blur to `0` (disabling post-processing on mobile for performance). On window `touchstart`, blur strength is immediately set to `1`.

```javascript
// Application.js — touch detection disables blur
window.addEventListener('touchstart', () => {
    this.config.touch = true
    this.passes.horizontalBlurPass.strength = 1
    this.passes.verticalBlurPass.strength = 1
}, { once: true })
```

**Glow:** A radial vignette glow centered at a configurable screen UV position `(0, 0.25)` with radius `0.7`, alpha `0.55`, and a pinkish tint `#ffcfe0`. This creates a subtle warm bloom around the center-top of the screen, drawing the eye toward the car and content.

**Why this matters for jevontimmons.com:**
- Your "subtle kinetic motion" design principle is well-served by controlled post-processing. A restrained glow pass (centered on the active section) and a minimal blur pass for depth-of-field would enhance the "mission control" atmosphere without being chaotic.
- The touch-adaptation pattern (disable expensive passes on mobile) is directly portable.
- Post-processing should be added **after** the per-letter shader effects are stable (Phase 2 milestone), not before.

### 3.2 Interaction Areas

Simon's area system is elegant and broadly applicable:

1. Each area has an invisible `mouseMesh` (a `PlaneGeometry`) for raycaster hit-testing.
2. On mousemove, a raycaster checks all area mouseMeshes. Hover enter/exit triggers `area.in()` / `area.out()` state changes.
3. On click, the currently hovered area triggers `area.interact()`.
4. Areas also detect car entry via physics overlap — driving into an area triggers the same interaction as clicking it.
5. Each area has state: `active`, `hasKey`, `testCar`, and can `activate()`, `deactivate()`, and emit `'interact'` events.

```javascript
// Areas.js — simplified hover detection
this.time.on('tick', () => {
    if (this.mouse.needsUpdate) {
        this.mouse.raycaster.setFromCamera(this.mouse.coordinates, this.camera.instance)
        const intersects = this.mouse.raycaster.intersectObjects(objects)
        if (intersects.length) {
            // Area hover enter
            this.mouse.currentArea = matchedArea
            this.mouse.currentArea.in(false)
        } else if (this.mouse.currentArea !== null) {
            // Area hover exit
            this.mouse.currentArea.out()
            this.mouse.currentArea = null
        }
    }
})
```

**Why this matters for jevontimmons.com:**
- Your Wingbeat 3D log cloud has the exact same requirement: invisible interaction zones on each log node, hover → tooltip, click → detail panel. This area pattern is the implementation template.
- For the Godot WASM integration (Phase 3), areas can bridge JS ↔ Godot events: clicking an area in the Three.js scene sends data into the Godot module.

### 3.3 Camera System

Simon's camera is more sophisticated than it appears:

- **Fixed isometric angle:** `(1.135, -1.45, 1.15)` normalized, creating a consistent 3/4 top-down view.
- **Eased target follow:** The camera smoothly tracks `this.target` (car position) with `easing = 0.15`. The camera position = `targetEased + angle * zoomDistance`.
- **Zoom:** Scroll-wheel (or two-finger pinch) adjusts zoom distance between `minDistance=14` and `maxDistance=29`. Eased with `easing=0.1`.
- **Pan:** Mouse drag on the ground plane offsets the camera. Raycaster hits an invisible 500×500 plane. Eased with `easing=0.1`.
- **Angle presets:** `this.angle.items.default` vs `this.angle.items.projects`. GSAP transitions between them. The `setAngle('projects')` call smoothly rotates the view.

```javascript
// Camera.js — angle presets
this.angle.items = {
    default: new THREE.Vector3(1.135, -1.45, 1.15),
    projects: new THREE.Vector3(0.38, -1.4, 1.63)
}
this.angle.set = (_name) => {
    gsap.to(this.angle.value, { ...angle, duration: 2, ease: 'power1.inOut' })
}
```

**Why this matters for jevontimmons.com:**
- Your "scroll through rooms" concept maps to camera transitions between section positions. Instead of WASD driving, the page scroll snaps the camera to the next section. Same camera architecture, different input driver.
- The angle-preset pattern with GSAP transitions is a direct template for your section-to-section camera moves.

### 3.4 Matcap Materials with Reveal

Simon uses pre-rendered matcap textures (shaded spheres) mapped onto ShaderMaterials. The reveal system:

1. A `uRevealProgress` uniform starts at `0` and animates to `1` via GSAP over 3 seconds.
2. The shader interpolates between a flat color and the full matcap-look based on progress.
3. All materials receive the same reveal progress uniform, so the entire world "materializes" in sync.

```javascript
// World/index.js — reveal animation
this.reveal.go = () => {
    gsap.fromTo(this.reveal, { matcapsProgress: 0 }, { matcapsProgress: 1, duration: 3 })
    gsap.fromTo(this.reveal, { floorShadowsProgress: 0 }, { floorShadowsProgress: 1, duration: 3, delay: 0.5 })
    gsap.fromTo(this.shadows, { alpha: 0 }, { alpha: 0.5, duration: 3, delay: 0.5 })
}
```

```javascript
// Time tick — broadcast reveal progress to all materials
this.time.on('tick', () => {
    for (const materialKey in this.materials.shades.items) {
        const material = this.materials.shades.items[materialKey]
        material.uniforms.uRevealProgress.value = this.reveal.matcapsProgress
    }
})
```

**Why this matters for jevontimmons.com:**
- Your current `updateLetterUniforms()` already does this — it broadcasts `uIntro` to all letter materials. The pattern is the same.
- For Phase 2's 10 distinct letter effects: the reveal-delay pattern (stagger each letter's reveal by `profile.offset`) adds a polished entrance sequence.

### 3.5 Texture-Based UI Labels

Simon avoids DOM overlays almost entirely. All text labels in the 3D scene are `PlaneGeometry` billboards with alpha-mapped PNG textures:

```javascript
// IntroSection.js — "PRESS START" label
this.startingScreen.startLabel.texture = new THREE.Texture(image)
this.startingScreen.startLabel.texture.magFilter = THREE.NearestFilter    // pixel-art crispness
this.startingScreen.startLabel.texture.minFilter = THREE.LinearFilter
this.startingScreen.startLabel.material = new THREE.MeshBasicMaterial({
    transparent: true,
    depthWrite: false,
    color: 0xffffff,
    alphaMap: this.startingScreen.startLabel.texture
})
```

Even loading bars use this technique — a plane with an alpha-map PNG whose opacity is driven by a `uLoadProgress` uniform.

**Why this matters for jevontimmons.com:**
- Your "clean panels, floating data" aesthetic in the Wingbeat Control Room (Phase 3+) is best served by this approach: render info cards, section headers, and tooltips as textured 3D planes rather than DOM elements. It keeps everything in the same visual space and avoids z-index battles.
- For Phase 1/2: the HTML fallback text is correct (accessibility). For Phase 3: consider rendering labels in-3D for cohesion.

### 3.6 GSAP as the Animation Backbone

Every transition, reveal, camera move, and state change uses GSAP:

```javascript
// Camera zoom ease
this.zoom.value += (this.zoom.targetValue - this.zoom.value) * this.zoom.easing

// But for discrete transitions:
gsap.to(this.angle.value, { ...angle, duration: 2, ease: 'power1.inOut' })
gsap.fromTo(this.reveal, { matcapsProgress: 0 }, { matcapsProgress: 1, duration: 3 })
gsap.to(this.startingScreen.loadingLabel.material, { opacity: 0, duration: 0.3 })
```

Simon mixes eased per-frame lerps (for continuous behaviors like zoom) with GSAP tweens (for discrete transitions). This is the right balance.

**Why this matters for jevontimmons.com:**
- Your Phase 1 `animate()` loop already uses continuous eased lerps (`THREE.MathUtils.lerp`). Good.
- For Phase 3 room transitions and panel reveals: add GSAP (lightweight, tree-shakeable, 30KB) for timed, choreographed sequences.

### 3.7 Resource Preloading with Progress

```javascript
// Resources.js — event-driven loading
this.loader.on('fileEnd', (_resource, _data) => {
    this.items[_resource.name] = _data
    this.trigger('progress', [this.loader.loaded / this.loader.toLoad])
})
this.loader.on('end', () => {
    this.trigger('ready')
})
```

Every 3D model loads with two GLBs: a `base` (visual mesh) and a `collision` (simplified physics mesh). Floor shadows are separate PNGs.

**Why this matters for jevontimmons.com:**
- Your Wingbeat log cloud data and Godot WASM module (Phase 3) should follow this pattern: preload everything, show a unified loading indicator, then reveal the full scene.
- For Phase 1/2: the font-loading `loadFirstAvailableFont()` already follows a minimal version of this pattern.

### 3.8 Touch and Mobile Adaptation

Simon handles mobile/touch explicitly at multiple levels:

1. **Input detection:** A single `touchstart` listener sets `this.config.touch = true` permanently. This gates all subsequent behaviors.
2. **Controls:** Car controls switch from keyboard (`'keydown'`) to on-screen touch joystick when `config.touch` is true.
3. **Post-processing:** Blur strength drops from `1` to `0` on touch devices (saves GPU).
4. **UI labels:** Different PNGs load for touch (`controls.png` vs `arrows.png`).
5. **Layout:** Instructions omit keyboard-arrow props on touch devices.

```javascript
// Application.js — touch detection
this.config.touch = false
window.addEventListener('touchstart', () => {
    this.config.touch = true
    this.world.controls.setTouch()
    this.passes.horizontalBlurPass.strength = 1
    this.passes.verticalBlurPass.strength = 1
}, { once: true })
```

**Why this matters for jevontimmons.com:**
- Your Phase 2 plan already includes `uLowQuality` detection for mobile GPUs (`/mali|adreno|powervr/i`). This is complementary — Simon's pattern detects input method, yours detects GPU capability. Both should coexist.
- For Phase 3: reduce particle counts, disable post-processing, and lower render resolution on touch devices automatically.

### 3.9 Engagement Tactics

**Starting screen → user action → reveal:**
The site shows a loading bar, then a "START" label. Nothing happens until the user clicks. This builds anticipation and earns the user's attention.

```javascript
// World/index.js — starting screen flow
resources.on('progress', (_progress) => {
    // Update loading bar fill
    area.floorBorder.material.uniforms.uLoadProgress.value = _progress
})
resources.on('ready', () => {
    // Show START label, activate area
    area.activate()
    gsap.to(loadingLabel.material, { opacity: 0, duration: 0.3 })
    gsap.to(startLabel.material, { opacity: 1, duration: 0.3, delay: 0.3 })
})
area.on('interact', () => {
    // User clicked → start the experience
    area.deactivate()
    gsap.to(startLabel.material, { opacity: 0, duration: 0.3 })
    this.start()
    window.setTimeout(() => this.reveal.go(), 600)
})
```

**Easter eggs:** Konami code (↑↑↓↓←→←→BA) attaches wigs to the car. Bowling pins can be knocked over. These don't distract from the core experience but reward exploration.

**Browser tab animation:** The `<title>` tag renders an ASCII car: `_______🚗____`. The car's position shifts as the user drives.

**Why this matters for jevontimmons.com:**
- Your "COMING SOON" splash already follows the intro-reveal pattern (text emerges from darkness). When it becomes the full portfolio, consider keeping a "click to enter" transition from the splash into the control room.
- Easter eggs: a Konami-code equivalent that unlocks a hidden shader experiment, or a secret Wingbeat log entry that spawns a unique 3D node.
- The browser tab trick: trivial to implement, surprisingly delightful.

### 3.10 Shader Architecture

Simon uses Vite's `vite-plugin-glsl` to import `.glsl` files as strings:

```javascript
// vite.config.js
import glsl from 'vite-plugin-glsl'
export default {
    plugins: [glsl()]
}
```

Shaders are organized as sibling `.vert` / `.frag` file pairs:

```
src/shaders/
├── partials/          # Shared GLSL snippets
├── blur/              # blur.vert + blur.frag
├── glows/             # glows.vert + glows.frag
├── matcap/            # matcap material shader
├── floor/             # floor rendering
├── floorShadow/       # shadow projection
├── shadow/            # drop shadows
├── areaFence/
├── areaFloorBorder/
└── projectBoard/
```

**Why this matters for jevontimmons.com:**
- Your Phase 1/2 inline GLSL template literals (`SHADER_VERTEX`, `SHADER_FRAGMENT`, `NOISE_GLSL`) are correct for a static-site constraint. Don't change this until you move to a build tool.
- When you migrate to Vite/SvelteKit (Phase 3+), adopt the `.glsl` file-per-effect pattern. Each letter's effect becomes its own shader file, much cleaner than a monolithic `SHADER_FRAGMENT` with 10 `effect*()` functions.
- The `partials/` pattern (shared noise, common math) becomes a `#include` system at build time.

---

## 4. What NOT to Borrow

| Aspect | Reason |
|--------|--------|
| **cannon.js physics engine** | Simon needs it for the drivable car and collidable props. Your Wingbeat nodes, text, and panels are displayed data — no physics simulation required. |
| **GLB 3D model pipeline** | Simon modeled every letter, prop, and wall in Blender. Your text is `TextGeometry` and your nodes are instanced primitives. Don't over-model — it's a time sink with diminishing returns for a data-driven portfolio. |
| **WASD keyboard controls** | Simon's site is desktop-first with a car metaphor. Your mission-control is scroll/click/tap-first. Keyboard shortcuts can be additive (e.g., `1-5` to jump between rooms) but not the primary input. |
| **Free-roam camera** | The car drives anywhere. Your "rooms" are authored editorial sections. Camera should be guided, section-bound, not free-flight. |
| **Spaghetti section code** | Simon's `IntroSection.js` is 200+ lines mixing wall placement, tile generation, object creation, and label setup. For your codebase: separate room layout from content population from interaction wiring. |
| **Third-party analytics** | Simon has Google Analytics hardcoded. Your Wingbeat tracker is self-hosted and privacy-first. Keep GA out. |
| **dat.gui in production** | Simon gated it behind `#debug` hash. You can adopt this pattern for shader parameter tuning in Phase 2, but never ship it to the public URL. |
| **Promotional popup** | Simon's Three.js Journey promotion (the cartoon boy with speech bubbles) is conversion-focused. Your portfolio is a showcase, not a funnel. Skip this pattern entirely. |

---

## 5. Direct Recommendations by Phase

### Phase 1 — Three.js Coming-Soon Splash (in progress)

| Lesson | Application |
|--------|------------|
| **Reveal sequence** (section 3.6) | Your text-emerging-from-darkness intro already mirrors Simon's reveal. Validate: is the stagger between letter reveals smooth enough? |
| **Touch adaptation** (section 3.8) | Your `uLowQuality` GPU detection is on the right track. Add Simon's `touchstart → reduceBlur` pattern if/when you add post-processing later. |
| **Fallback HTML** (section 3.5) | Simon uses no HTML fallback (pure WebGL dependency). Your HTML fallback is superior for accessibility. Keep it. |
| **Per-letter effects** | Your `ShaderMaterial` + `uEffectType` branching is more technically interesting than Simon's static GLB letters with matcap materials. Lean into this advantage — each letter as a live-shaded experiment is uniquely yours. |

### Phase 2 — Shader Sandbox

| Lesson | Application |
|--------|------------|
| **Shared shader partials** (section 3.10) | Your `NOISE_GLSL` constant is already a shared partial. If you add more utility functions (e.g., `PALETTE_GLSL`, `EASING_GLSL`), keep them as separate constants prepended to the fragment shader. |
| **Post-processing** (section 3.1) | Simon's blur + glow pipeline is ~40 lines each. After all 10 effects are stable, add a single glow pass for a warm bloom. Keep it disabled on mobile. |
| **Shader organization** (section 3.10) | When your shader sandbox transitions from inline GLSL to files (Phase 3+), adopt one file per effect: `effectElectric.glsl`, `effectDissolve.glsl`, etc. |
| **dev-only debug** (section 4) | Add a `#debug` hash check to show a parameter panel (lil-gui or dat.gui) for tuning each effect's intensity, speed, and color in real-time during development. |

### Phase 3+ — Wingbeat Control Room

| Lesson | Application |
|--------|------------|
| **Section-based world** (section 2.3) | Your "rooms of the control center" maps directly to Simon's section system. Each room: a world-space position, its own 3D content, its own interaction areas, and a camera transition to reach it. |
| **Interaction areas** (section 3.2) | Simon's `Area` class (raycaster hover → state change → click to interact) is the blueprint for your Wingbeat log nodes. Each node: an invisible interaction plane, hover shows tooltip, click opens the detail panel. |
| **Camera transitions** (section 3.3) | Simon's `angle.set('projects')` with GSAP 2-second transition. Your scroll: snap camera to the next room with the same GSAP-driven smooth move. |
| **Texture-based UI** (section 3.5) | Render Wingbeat data cards, section headers, and tooltips as `PlaneGeometry` with alpha-mapped textures in the 3D scene rather than DOM overlays. Keeps the "mission control" visual cohesion intact. |
| **Resource preloading** (section 3.7) | Wingbeat log data (JSON fetch) + Godot WASM module + 3D assets → unified loading indicator → then reveal the full control room. |
| **GSAP for transitions** (section 3.6) | Every room-enter, panel-open, node-select uses `gsap.to()` for smooth choreography. Mixed with per-frame lerps for continuous behaviors (particles, camera drift). |
| **Engagement** (section 3.9) | Keep the "click to enter" from the COMING SOON splash into the control room. A hidden shader experiment unlockable via Konami code. Subtle UI sounds on node hover/click (use Howler.js or the Web Audio API directly). |

---

## 6. The Central Metaphor

Bruno Simon's portfolio works because it has a clear, singular metaphor: **you drive a car around a miniature world.**

Your README already defines yours: **a calm mission-control center for your brain — clean panels, floating data, and playful experiments.**

Every decision should reinforce this:

| Element | Simon's Metaphor | Your Metaphor |
|---------|-----------------|---------------|
| **Cursor** | A car | A floating scanner orb or data probe |
| **Navigation** | WASD driving between sections | Scroll/click between control-room modules |
| **Content** | 3D props you bump into | 3D data nodes you hover and inspect |
| **Panels** | Alpha-mapped plane labels | Data-card planes with live Wingbeat info |
| **Atmosphere** | Warm pink glow + engine hum | Cool blue/amber glow + subtle data-stream sounds |
| **Easter eggs** | Konami → wigs, bowling | Konami → hidden shader experiment, secret log entry |

The metaphor doesn't need to be as literal as a car. "Mission control" is already specific enough to guide every design and interaction choice.

---

## 7. Source Files Referenced

For future deep-dives, the key files in `brunosimon/folio-2019` are:

| File | What It Teaches |
|------|----------------|
| `src/javascript/Application.js` | App-level orchestration, boot sequence, post-processing setup |
| `src/javascript/World/index.js` | Section system, reveal animation, starting-screen state machine |
| `src/javascript/World/Areas.js` + `Area.js` | Raycaster-based interaction zones, hover/click state management |
| `src/javascript/Camera.js` | Isometric angle system, zoom/pan, angle presets, GSAP transitions |
| `src/javascript/Resources.js` | Asset preloading with progress events |
| `src/index.html` | Minimal HTML shell, meta tags, canvas element |
| `src/style/main.css` | Canvas styling (none — just `position: fixed; inset: 0`) |
| `vite.config.js` | GLSL plugin, build config, publicDir path |
| `src/shaders/blur/` | Separable Gaussian blur post-processing pass |
| `src/shaders/glows/` | Radial glow/vignette post-processing pass |
| `src/javascript/Utils/Sizes.js` | Viewport sizing + resize event emitter |
| `src/javascript/Utils/Time.js` | RAF loop + delta time + event emitter |

---

## 8. Summary

Bruno Simon's folio-2019 is a masterclass in **controlled ambition**. It's technically impressive (physics, custom shaders, 3D models, sound design) but never chaotic. The car metaphor provides a clear interaction model that makes the complexity feel natural.

For jevontimmons.com, the highest-value takeaways are:

1. **The section/world-coordinates pattern** for your "rooms of the control center."
2. **The interaction-area pattern** for Wingbeat log node hover/click detection.
3. **The GSAP-driven camera transition** for smooth room-to-room navigation.
4. **The texture-based UI in 3D** for cohesive "mission control" panels.
5. **The resource-preloading-with-progress** for a polished loading experience.
6. **The metaphor-first design** — every element reinforcing "calm mission control."

The Phase 1/2 per-letter shader approach is already more sophisticated than Simon's text rendering. Continue developing that as a differentiating feature.
