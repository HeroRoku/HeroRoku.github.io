# Three.js Coming Soon Splash Design

Date: 2026-05-06

## Purpose

Replace the current public portfolio with a minimal, controlled landing page while the larger interactive portfolio is designed and built. The page should make `jevontimmons.com` feel intentionally under construction instead of stale, and should become the first small sandbox for learning Three.js, 3D rendering, and shader experimentation.

## Scope

This phase is intentionally small:

- Keep the existing GitHub Pages repository and `CNAME` domain setup.
- Replace the current `index.html` experience with a black full-screen Three.js scene.
- Load Three.js from a CDN with no Vite, npm, or build tooling yet.
- Display a 3D `COMING SOON` message that emerges from darkness.
- Include a simple non-WebGL fallback so the page still communicates clearly.

Out of scope for this phase:

- Vite or SvelteKit migration.
- Godot/WebAssembly embedding.
- Wingbeat MCP integration.
- Full portfolio content, projects, writing, or case studies.
- Complex asset pipelines or custom shader files.

## Recommended Approach

Use a single static `index.html` file with a Three.js ES module import from a CDN.

This keeps the deployment path simple and preserves GitHub Pages compatibility. It also gives a clear place to start learning Three.js concepts: scene, camera, renderer, geometry, materials, lighting, animation loop, resize handling, and graceful fallback behavior.

## Visual Direction

The page should feel like a quiet void rather than a generic construction page:

- Black background.
- Centered 3D text: `COMING SOON`.
- Use the selected **Shader Seed** direction from the visual companion: dark and restrained, with subtle visual noise/distortion cues that can become real shader work later.
- Text begins low, dim, or partially hidden, then slowly emerges into view.
- Subtle camera drift and slow text movement make the scene feel alive.
- Minimal lighting, avoiding bright colors or busy effects.
- Optional tiny footer text can say `jevontimmons.com` or remain absent for maximum restraint.

The first version should be stable and understated. Future iterations can add personality through custom shaders, particles, post-processing, or a portal/gateway motif.

## Architecture

```text
GitHub Pages root
├── CNAME              # remains jevontimmons.com
├── index.html         # full-screen Three.js splash
├── assets/            # legacy assets retained unless later removed
└── images/            # legacy images retained unless later removed
```

`index.html` will contain:

- Basic metadata and responsive viewport settings.
- Inline CSS for black full-screen layout and fallback text.
- A visible fallback message in HTML.
- A module script importing Three.js from a CDN.
- Scene setup, text creation, animation, resize handling, and error handling.

## Custom Font Compatibility

The `COMING SOON` text should be designed so a custom font can be used. In Three.js, ordinary CSS web fonts do not automatically become extruded 3D text geometry. The implementation should account for that constraint explicitly.

Supported phase-1 strategies, in order of preference:

1. **Converted Three.js font JSON:** use `FontLoader` + `TextGeometry` with a local `.typeface.json` font file. This gives true extruded 3D text and keeps the CDN/static approach simple. A `.ttf` or `.otf` source font must be converted before use.
2. **CSS/HTML fallback font:** use the same visual font family for fallback text, so the page still looks intentional if WebGL or font loading fails.
3. **Future Vite phase:** migrate to a richer text pipeline if needed, such as SDF text or shader-focused text rendering that can load `.woff`/`.ttf` files more directly.

If no custom typeface JSON is available during the first implementation pass, use a clearly isolated default font loader path so a custom font can be dropped in later without rewriting the scene.

## Three.js Scene Design

Initial scene elements:

- `Scene`: black background.
- `PerspectiveCamera`: centered, slightly pulled back.
- `WebGLRenderer`: antialias enabled, alpha disabled, device pixel ratio capped for performance.
- Text mesh: generated from a loaded Three.js font, using `TextGeometry` and a standard/physical material.
- Lights: low-intensity ambient light plus a directional or point light.
- Animation loop: raises/fades/rotates the text subtly and moves the camera slightly over time.

The implementation should avoid unnecessary complexity while keeping the code readable enough to modify during future Three.js practice.

## Shader-Friendly Future Path

The first version should use built-in Three.js materials so it is easy to debug. The code should still be organized so later shader experiments are straightforward:

- Keep material creation isolated.
- Keep animation timing explicit.
- Keep scene object references easy to find.
- Avoid scattering magic numbers through unrelated code.

Future experiments can include:

- Custom GLSL text material.
- Noise-based surface distortion.
- Bloom/post-processing.
- Mouse-reactive camera or text deformation.
- Particle field emerging from the text.
- A portal/gateway scene that leads into the eventual interactive portfolio.

## Error Handling and Fallback

If JavaScript, CDN loading, font loading, or WebGL fails, the page should still show a readable black-screen fallback with `COMING SOON`.

The Three.js scene should hide or visually supersede the fallback only after initialization succeeds. This avoids a blank page for visitors on unsupported devices.

## Testing and Verification

Verify the phase by:

- Opening `index.html` locally in a browser or serving it with a simple local static server.
- Confirming the page renders a black full-screen scene.
- Confirming `COMING SOON` is visible and animated.
- Confirming the layout adapts to window resizing.
- Confirming the fallback text exists in the HTML.
- Confirming `CNAME` still contains `jevontimmons.com`.

## Deployment Notes

GitHub Pages should continue serving the repository root. No DNS change is required because the domain is already controlled and `CNAME` already points this Pages site to `jevontimmons.com`.

If deployment is handled through normal git pushes, the only required production change for phase 1 is the updated `index.html`.
