# Three.js Coming Soon Splash Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the current portfolio homepage with a black Three.js `COMING SOON` splash that supports future custom fonts and shader experiments.

**Architecture:** Keep the site static for GitHub Pages. `index.html` owns the full page: HTML fallback, CSS, CDN Three.js imports, text scene setup, animation loop, resize handling, and WebGL/font error fallback. Custom 3D fonts are supported through a drop-in `assets/fonts/coming-soon.typeface.json` file, with a CDN Three.js font fallback if the local file is absent.

**Tech Stack:** Static HTML, inline CSS, JavaScript ES modules, Three.js from jsDelivr CDN, `FontLoader`, `TextGeometry`, GitHub Pages.

---

## File Structure

- Modify: `.gitignore` — ignore visual companion files and macOS metadata so generated brainstorming artifacts are not committed.
- Create: `assets/fonts/README.md` — document the exact custom font asset names this static Three.js page will look for.
- Modify: `index.html` — replace the legacy portfolio template with the Three.js coming-soon scene.
- Preserve: `CNAME` — keep `jevontimmons.com` attached to GitHub Pages.

---

### Task 1: Add Repo Hygiene and Font Asset Notes

**Files:**
- Modify: `.gitignore`
- Create: `assets/fonts/README.md`

- [ ] **Step 1: Add generated/local artifacts to `.gitignore`**

Create `.gitignore` if it does not exist, or append these lines if it does:

```gitignore
.DS_Store
.superpowers/
```

- [ ] **Step 2: Create the custom font notes file**

Create `assets/fonts/README.md` with:

```markdown
# Font Assets

The static Three.js splash can use a custom font for the 3D `COMING SOON` text.

For true Three.js `TextGeometry`, place a converted font at:

```text
assets/fonts/coming-soon.typeface.json
```

`FontLoader` cannot load ordinary `.ttf`, `.otf`, or CSS web fonts directly for extruded `TextGeometry`. Convert the source font to Three.js typeface JSON before using it.

Optional fallback styling can use:

```text
assets/fonts/coming-soon.woff2
```

If the local typeface JSON file is missing, `index.html` falls back to a CDN-hosted Three.js example font so the scene still renders.
```

- [ ] **Step 3: Verify the files exist**

Run:

```bash
test -f .gitignore && test -f assets/fonts/README.md
```

Expected: command exits successfully with no output.

---

### Task 2: Replace the Homepage with the Three.js Splash

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Replace `index.html` with the static splash**

Set `index.html` to:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta
      name="description"
      content="Jevon Timmons portfolio is being rebuilt into an interactive 3D experience."
    />
    <title>Jevon Timmons — Coming Soon</title>
    <style>
      @font-face {
        font-family: "ComingSoonCustom";
        src: url("assets/fonts/coming-soon.woff2") format("woff2");
        font-display: swap;
      }

      :root {
        color-scheme: dark;
        background: #000;
        color: #fff;
        font-family: ComingSoonCustom, Inter, ui-sans-serif, system-ui, -apple-system,
          BlinkMacSystemFont, "Segoe UI", sans-serif;
      }

      * {
        box-sizing: border-box;
      }

      html,
      body {
        width: 100%;
        height: 100%;
        margin: 0;
        overflow: hidden;
        background: #000;
      }

      body {
        min-height: 100vh;
      }

      #scene {
        position: fixed;
        inset: 0;
        z-index: 1;
      }

      #scene canvas {
        display: block;
        width: 100%;
        height: 100%;
      }

      .fallback {
        position: fixed;
        inset: 0;
        z-index: 0;
        display: grid;
        place-items: center;
        padding: 2rem;
        text-align: center;
        background:
          radial-gradient(circle at 50% 55%, rgba(255, 255, 255, 0.08), transparent 24rem),
          #000;
      }

      .fallback__title {
        margin: 0;
        font-size: clamp(2.8rem, 11vw, 9rem);
        line-height: 0.88;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        text-shadow: 0 0 2rem rgba(255, 255, 255, 0.18);
      }

      .fallback__note {
        position: fixed;
        left: 50%;
        bottom: 1.5rem;
        transform: translateX(-50%);
        margin: 0;
        color: rgba(255, 255, 255, 0.45);
        font-size: 0.78rem;
        letter-spacing: 0.28em;
        text-transform: uppercase;
      }

      .is-webgl-ready .fallback {
        opacity: 0;
        transition: opacity 900ms ease;
      }

      @media (prefers-reduced-motion: reduce) {
        .fallback__title {
          text-shadow: none;
        }
      }
    </style>
  </head>
  <body>
    <main class="fallback" aria-label="Coming soon">
      <div>
        <h1 class="fallback__title">Coming<br />Soon</h1>
        <p class="fallback__note">jevontimmons.com</p>
      </div>
    </main>

    <div id="scene" aria-hidden="true"></div>

    <script type="module">
      import * as THREE from "https://cdn.jsdelivr.net/npm/three@0.176.0/build/three.module.js";
      import { FontLoader } from "https://cdn.jsdelivr.net/npm/three@0.176.0/examples/jsm/loaders/FontLoader.js";
      import { TextGeometry } from "https://cdn.jsdelivr.net/npm/three@0.176.0/examples/jsm/geometries/TextGeometry.js";

      const FONT_CANDIDATES = [
        "assets/fonts/coming-soon.typeface.json",
        "https://cdn.jsdelivr.net/npm/three@0.176.0/examples/fonts/helvetiker_regular.typeface.json",
      ];

      const container = document.querySelector("#scene");
      const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
      const clock = new THREE.Clock();

      let renderer;
      let camera;
      let scene;
      let textGroup;
      let textMaterial;
      let noiseField;

      init().catch((error) => {
        console.warn("Three.js splash failed; using HTML fallback.", error);
        if (renderer?.domElement?.parentNode) {
          renderer.domElement.parentNode.removeChild(renderer.domElement);
        }
      });

      async function init() {
        if (!container) {
          throw new Error("Scene container not found.");
        }

        scene = new THREE.Scene();
        scene.background = new THREE.Color(0x000000);
        scene.fog = new THREE.FogExp2(0x000000, 0.055);

        camera = new THREE.PerspectiveCamera(42, window.innerWidth / window.innerHeight, 0.1, 100);
        camera.position.set(0, 0.45, 8.4);

        renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false, powerPreference: "high-performance" });
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.outputColorSpace = THREE.SRGBColorSpace;
        container.appendChild(renderer.domElement);

        addLights();
        addNoiseField();

        const font = await loadFirstAvailableFont(FONT_CANDIDATES);
        addComingSoonText(font);

        document.body.classList.add("is-webgl-ready");
        window.addEventListener("resize", handleResize);
        animate();
      }

      function addLights() {
        scene.add(new THREE.AmbientLight(0xffffff, 0.12));

        const keyLight = new THREE.PointLight(0xffffff, 3.8, 18);
        keyLight.position.set(-2.6, 3.1, 4.2);
        scene.add(keyLight);

        const rimLight = new THREE.PointLight(0x9fb7ff, 1.2, 14);
        rimLight.position.set(3.2, -1.8, 3.4);
        scene.add(rimLight);
      }

      function addNoiseField() {
        const geometry = new THREE.BufferGeometry();
        const count = 900;
        const positions = new Float32Array(count * 3);

        for (let index = 0; index < count; index += 1) {
          const stride = index * 3;
          positions[stride] = (Math.random() - 0.5) * 15;
          positions[stride + 1] = (Math.random() - 0.5) * 8;
          positions[stride + 2] = -Math.random() * 12;
        }

        geometry.setAttribute("position", new THREE.BufferAttribute(positions, 3));

        const material = new THREE.PointsMaterial({
          color: 0xffffff,
          size: 0.012,
          transparent: true,
          opacity: 0.18,
          depthWrite: false,
        });

        noiseField = new THREE.Points(geometry, material);
        scene.add(noiseField);
      }

      async function loadFirstAvailableFont(urls) {
        const loader = new FontLoader();

        for (const url of urls) {
          try {
            return await new Promise((resolve, reject) => {
              loader.load(url, resolve, undefined, reject);
            });
          } catch (error) {
            console.warn(`Unable to load font: ${url}`, error);
          }
        }

        throw new Error("No Three.js font could be loaded.");
      }

      function addComingSoonText(font) {
        const geometry = new TextGeometry("COMING SOON", {
          font,
          size: 0.92,
          depth: 0.22,
          curveSegments: 12,
          bevelEnabled: true,
          bevelThickness: 0.025,
          bevelSize: 0.018,
          bevelSegments: 5,
        });

        geometry.computeBoundingBox();
        geometry.center();

        textMaterial = new THREE.MeshStandardMaterial({
          color: 0xf4f4f4,
          roughness: 0.62,
          metalness: 0.18,
          transparent: true,
          opacity: 0,
        });

        const textMesh = new THREE.Mesh(geometry, textMaterial);
        textMesh.castShadow = false;
        textMesh.receiveShadow = false;

        textGroup = new THREE.Group();
        textGroup.add(textMesh);
        textGroup.position.set(0, -1.25, 0);
        textGroup.rotation.x = -0.52;
        scene.add(textGroup);
      }

      function animate() {
        const elapsed = clock.getElapsedTime();
        const intro = Math.min(elapsed / 5.2, 1);
        const easedIntro = 1 - Math.pow(1 - intro, 3);

        if (textGroup && textMaterial) {
          textGroup.position.y = THREE.MathUtils.lerp(-1.25, 0, easedIntro);
          textGroup.rotation.x = THREE.MathUtils.lerp(-0.52, -0.12, easedIntro);
          textGroup.rotation.y = Math.sin(elapsed * 0.18) * 0.045;
          textMaterial.opacity = THREE.MathUtils.lerp(0, 0.92, easedIntro);
        }

        if (!reduceMotion) {
          camera.position.x = Math.sin(elapsed * 0.16) * 0.18;
          camera.position.y = 0.45 + Math.cos(elapsed * 0.13) * 0.08;
          camera.lookAt(0, 0, 0);

          if (noiseField) {
            noiseField.rotation.y = elapsed * 0.012;
            noiseField.rotation.x = Math.sin(elapsed * 0.08) * 0.015;
          }
        }

        renderer.render(scene, camera);
        requestAnimationFrame(animate);
      }

      function handleResize() {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      }
    </script>
  </body>
</html>
```

- [ ] **Step 2: Confirm the fallback text exists in the HTML**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
html = Path('index.html').read_text()
assert 'Coming<br />Soon' in html
assert 'FONT_CANDIDATES' in html
assert 'assets/fonts/coming-soon.typeface.json' in html
assert 'FontLoader' in html
assert 'TextGeometry' in html
print('index.html contains fallback and Three.js font hooks')
PY
```

Expected output:

```text
index.html contains fallback and Three.js font hooks
```

---

### Task 3: Verify Static Site Behavior Locally

**Files:**
- Read: `index.html`
- Read: `CNAME`

- [ ] **Step 1: Start a local static server**

Run:

```bash
python3 -m http.server 4173
```

Expected output includes:

```text
Serving HTTP on :: port 4173
```

- [ ] **Step 2: Browser-check the splash**

Open:

```text
http://localhost:4173
```

Expected:

- A black full-screen page appears.
- `COMING SOON` renders as 3D text.
- The text slowly emerges upward from the dark scene.
- Subtle point/noise particles are visible but restrained.
- Resizing the browser keeps the scene full-screen.

- [ ] **Step 3: Confirm custom domain config is preserved**

Run:

```bash
python3 - <<'PY'
from pathlib import Path
assert Path('CNAME').read_text().strip() == 'jevontimmons.com'
print('CNAME preserved: jevontimmons.com')
PY
```

Expected output:

```text
CNAME preserved: jevontimmons.com
```

---

### Task 4: Review Git Changes Before Completion

**Files:**
- Review: `.gitignore`
- Review: `assets/fonts/README.md`
- Review: `index.html`
- Review: `docs/superpowers/specs/2026-05-06-threejs-coming-soon-design.md`
- Review: `docs/superpowers/plans/2026-05-06-threejs-coming-soon.md`

- [ ] **Step 1: Check working tree status**

Run:

```bash
git status --short
```

Expected: changes include the updated spec, new plan, new/updated `.gitignore`, font notes, and modified `index.html`. `.superpowers/` should not appear after `.gitignore` is added.

- [ ] **Step 2: Review the patch**

Run:

```bash
git diff -- index.html .gitignore assets/fonts/README.md docs/superpowers/specs/2026-05-06-threejs-coming-soon-design.md docs/superpowers/plans/2026-05-06-threejs-coming-soon.md
```

Expected: patch only contains the coming-soon splash, custom font notes, generated-artifact ignores, and planning/spec documentation.

- [ ] **Step 3: Commit only if explicitly requested**

Because repository policy requires explicit user permission before committing, only run this if the user asks for a commit:

```bash
git add index.html .gitignore assets/fonts/README.md docs/superpowers/specs/2026-05-06-threejs-coming-soon-design.md docs/superpowers/plans/2026-05-06-threejs-coming-soon.md
git commit -m "Replace portfolio with Three.js coming soon splash"
```

Expected: commit succeeds and `git status --short` no longer shows the committed files.
