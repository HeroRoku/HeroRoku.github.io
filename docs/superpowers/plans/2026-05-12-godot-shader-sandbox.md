# Phase 2: Godot Shader Sandbox Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Expand the per-letter fragment shader from a simple color pulse into distinct visual effects per letter, ported from Godot shader concepts, making the coming-soon splash a live GLSL learning lab.

**Architecture:** All GLSL code stays inline in `index.html` as template literal strings. The fragment shader branches on `uEffectType` to call a dedicated effect function for each letter. A shared noise library string (`NOISE_GLSL`) is prepended to the fragment shader. The vertex shader gains a `vUv` varying so UV-dependent effects work. The existing `LETTER_PROFILES` array and `createLetterMaterial` factory remain unchanged. A `uLowQuality` uniform allows mobile devices to fall back to the simple pulse shader.

**Tech Stack:** Static HTML, JavaScript ES modules, Three.js from CDN (jsDelivr), `ShaderMaterial`, inline GLSL ES 1.0, Python stdlib verification.

---

## File Structure

- Modify: `index.html` — expand vertex/fragment shaders, add noise library, add effect functions, add `uLowQuality` detection
- Modify: `scripts/verify-coming-soon.py` — remove Phase 1 constraints that block Phase 2 (no UV, no noise), add Phase 2 assertions

---

### Task 1: Update Verification Script for Phase 2

**Files:**
- Modify: `scripts/verify-coming-soon.py`

- [ ] **Step 1: Remove stale constraints and add Phase 2 assertions**

Replace the entire `scripts/verify-coming-soon.py` with:

```python
import json
import re
from pathlib import Path


ROOT = Path(__file__).resolve().parents[1]
html = (ROOT / "index.html").read_text()
cname = (ROOT / "CNAME").read_text().strip()
typeface_path = ROOT / "assets" / "fonts" / "coming-soon.typeface.json"
woff2_path = ROOT / "assets" / "fonts" / "coming-soon.woff2"


required_hooks = [
    "Coming<br />Soon",
    "FONT_CANDIDATES",
    "assets/fonts/coming-soon.typeface.json",
    "FontLoader",
    "TextGeometry",
    '<script type="importmap">',
    '"three/addons/"',
    "LETTER_PROFILES",
    "createLetterMaterial",
    "SHADER_VERTEX",
    "SHADER_FRAGMENT",
    "updateLetterUniforms",
    "uEffectType",
    "uTime",
    "uIntro",
    "new THREE.ShaderMaterial",
    "SHADER_MODE",
    "basic-per-letter",
    "TEXT_GEOMETRY_OPTIONS",
    "TEXT_LAYOUT",
    '<meta name="theme-color" content="#000000" />',
    "#scene {",
    "opacity: 0;",
    ".is-webgl-ready #scene",
    "opacity: 1;",
    "NOISE_GLSL",
    "vUv",
    "uLowQuality",
    "effectDissolve",
    "effectScanline",
    "effectChromatic",
    "effectGlitch",
    "effectElectric",
    "effectRipple",
    "effectBeam",
    "effectSmoke",
    "effectRing",
    "effectMolten",
]


for hook in required_hooks:
    assert hook in html, f"Missing required hook: {hook}"

assert "new TextGeometry(TEXT" not in html, "Whole-phrase TextGeometry should be replaced with per-character geometry"
assert html.count("new THREE.ShaderMaterial") == 1, "Letter material creation should be centralized in one factory"
assert len(re.findall(r"letter:\s*\"[A-Z]\"", html)) == 10, "COMING SOON should have 10 non-space letter profiles"
assert typeface_path.exists(), "Local typeface JSON should exist to avoid a first-load 404"
typeface = json.loads(typeface_path.read_text())
assert "glyphs" in typeface and typeface["glyphs"], "Typeface JSON should contain glyph data"
missing_glyphs = sorted(set("COMINGSOON") - set(typeface["glyphs"]))
assert not missing_glyphs, f"Typeface JSON is missing required glyphs: {missing_glyphs}"
if not woff2_path.exists():
    assert "coming-soon.woff2" not in html, "Do not reference missing optional WOFF2 font asset"
assert cname == "jevontimmons.com", "CNAME must remain jevontimmons.com"

print("coming-soon splash verification passed")
```

- [ ] **Step 2: Run the verification script and confirm it fails**

Run:

```bash
cd .worktrees/threejs-coming-soon && python3 scripts/verify-coming-soon.py
```

Expected: FAILS — `NOISE_GLSL`, `vUv`, `uLowQuality`, and all `effect*` hooks are missing from current `index.html`.

---

### Task 2: Add UV Varying, Noise Library, and Shader Shell to `index.html`

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add `vUv` varying to the vertex shader**

Replace the current `SHADER_VERTEX` constant with:

```javascript
const SHADER_VERTEX = `
  varying vec2 vUv;

  void main() {
    vUv = uv;
    gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
  }
`;
```

- [ ] **Step 2: Add `NOISE_GLSL` shared library constant**

Insert this constant before `SHADER_FRAGMENT` in the script section. This is a standard 3D Simplex noise by Ian McEwan/Ashima Arts, adapted for GLSL ES 1.0:

```javascript
const NOISE_GLSL = `
  vec3 mod289(vec3 x) { return x - floor(x * (1.0 / 289.0)) * 289.0; }
  vec4 mod289(vec4 x) { return x - floor(x * (1.0 / 289.0)) * 289.0; }
  vec4 permute(vec4 x) { return mod289(((x * 34.0) + 10.0) * x); }
  vec4 taylorInvSqrt(vec4 r) { return 1.79284291400159 - 0.85373472095314 * r; }

  float snoise(vec3 v) {
    const vec2 C = vec2(1.0 / 6.0, 1.0 / 3.0);
    const vec4 D = vec4(0.0, 0.5, 1.0, 2.0);

    vec3 i  = floor(v + dot(v, C.yyy));
    vec3 x0 = v - i + dot(i, C.xxx);

    vec3 g = step(x0.yzx, x0.xyz);
    vec3 l = 1.0 - g;
    vec3 i1 = min(g.xyz, l.zxy);
    vec3 i2 = max(g.xyz, l.zxy);

    vec3 x1 = x0 - i1 + C.xxx;
    vec3 x2 = x0 - i2 + C.yyy;
    vec3 x3 = x0 - D.yyy;

    i = mod289(i);
    vec4 p = permute(permute(permute(
              i.z + vec4(0.0, i1.z, i2.z, 1.0))
            + i.y + vec4(0.0, i1.y, i2.y, 1.0))
            + i.x + vec4(0.0, i1.x, i2.x, 1.0));

    float n_ = 0.142857142857;
    vec3  ns = n_ * D.wyz - D.xzx;

    vec4 j = p - 49.0 * floor(p * ns.z * ns.z);

    vec4 x_ = floor(j * ns.z);
    vec4 y_ = floor(j - 7.0 * x_);

    vec4 x = x_ * ns.x + ns.yyyy;
    vec4 y = y_ * ns.x + ns.yyyy;
    vec4 h = 1.0 - abs(x) - abs(y);

    vec4 b0 = vec4(x.xy, y.xy);
    vec4 b1 = vec4(x.zw, y.zw);

    vec4 s0 = floor(b0) * 2.0 + 1.0;
    vec4 s1 = floor(b1) * 2.0 + 1.0;
    vec4 sh = -step(h, vec4(0.0));

    vec4 a0 = b0.xzyw + s0.xzyw * sh.xxyy;
    vec4 a1 = b1.xzyw + s1.xzyw * sh.zzww;

    vec3 p0 = vec3(a0.xy, h.x);
    vec3 p1 = vec3(a0.zw, h.y);
    vec3 p2 = vec3(a1.xy, h.z);
    vec3 p3 = vec3(a1.zw, h.w);

    vec4 norm = taylorInvSqrt(vec4(dot(p0, p0), dot(p1, p1), dot(p2, p2), dot(p3, p3)));
    p0 *= norm.x;
    p1 *= norm.y;
    p2 *= norm.z;
    p3 *= norm.w;

    vec4 m = max(0.5 - vec4(dot(x0, x0), dot(x1, x1), dot(x2, x2), dot(x3, x3)), 0.0);
    m = m * m;
    return 105.0 * dot(m * m, vec4(dot(p0, x0), dot(p1, x1), dot(p2, x2), dot(p3, x3)));
  }
`;
```

- [ ] **Step 3: Replace `SHADER_FRAGMENT` with the branching shell and all 10 effect stubs**

Replace the current `SHADER_FRAGMENT` constant with:

```javascript
const SHADER_FRAGMENT = `
  varying vec2 vUv;

  uniform float uTime;
  uniform float uIntro;
  uniform float uOpacity;
  uniform float uIntensity;
  uniform float uEffectType;
  uniform float uOffset;
  uniform float uLowQuality;
  uniform vec3 uBaseColor;

  vec4 effectElectric(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 2.0 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  vec4 effectRipple(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 1.5 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  vec4 effectScanline(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 1.8 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  vec4 effectBeam(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 2.2 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  vec4 effectDissolve(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 1.4 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  vec4 effectChromatic(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 1.6 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  vec4 effectSmoke(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 1.3 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  vec4 effectRing(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 1.7 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  vec4 effectMolten(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 1.9 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  vec4 effectGlitch(vec3 base, vec2 uv, float t, float intensity) {
    float pulse = 0.88 + 0.12 * sin(t * 2.5 + uOffset);
    return vec4(base * pulse, 1.0);
  }

  void main() {
    float settled = smoothstep(0.58, 1.0, uIntro);
    float introFade = 0.82 + settled * 0.18;

    vec3 base = uBaseColor * introFade;
    vec4 effect;

    if (uLowQuality > 0.5) {
      float pulse = 0.88 + 0.12 * sin(uTime + uOffset);
      effect = vec4(base * pulse, 1.0);
    } else {
      if (uEffectType < 0.5) {
        effect = effectElectric(base, vUv, uTime, uIntensity);
      } else if (uEffectType < 1.5) {
        effect = effectRipple(base, vUv, uTime, uIntensity);
      } else if (uEffectType < 2.5) {
        effect = effectScanline(base, vUv, uTime, uIntensity);
      } else if (uEffectType < 3.5) {
        effect = effectBeam(base, vUv, uTime, uIntensity);
      } else if (uEffectType < 4.5) {
        effect = effectDissolve(base, vUv, uTime, uIntensity);
      } else if (uEffectType < 5.5) {
        effect = effectChromatic(base, vUv, uTime, uIntensity);
      } else if (uEffectType < 6.5) {
        effect = effectSmoke(base, vUv, uTime, uIntensity);
      } else if (uEffectType < 7.5) {
        effect = effectRing(base, vUv, uTime, uIntensity);
      } else if (uEffectType < 8.5) {
        effect = effectMolten(base, vUv, uTime, uIntensity);
      } else {
        effect = effectGlitch(base, vUv, uTime, uIntensity);
      }
    }

    gl_FragColor = vec4(effect.rgb, uOpacity);
  }
`;
```

- [ ] **Step 4: Add `uLowQuality` uniform and noise prepend to `createLetterMaterial`**

Update `createLetterMaterial` — add `uLowQuality` uniform and change `fragmentShader` to prepend `NOISE_GLSL`:

```javascript
function createLetterMaterial(profile) {
  return new THREE.ShaderMaterial({
    vertexShader: SHADER_VERTEX,
    fragmentShader: NOISE_GLSL + SHADER_FRAGMENT,
    uniforms: {
      uTime: { value: 0 },
      uIntro: { value: 0 },
      uOpacity: { value: 0 },
      uBaseIntensity: { value: profile.intensity },
      uIntensity: { value: profile.intensity },
      uEffectType: { value: profile.effectType },
      uOffset: { value: profile.offset },
      uBaseColor: { value: new THREE.Color(profile.color) },
      uLowQuality: { value: 0 },
    },
    transparent: true,
    depthWrite: true,
    depthTest: true,
  });
}
```

- [ ] **Step 5: Add low-quality detection and set `uLowQuality` in `updateLetterUniforms`**

Add the GPU detection block before `updateLetterUniforms` and update the function:

```javascript
const isLowQuality = (() => {
  const canvas = document.createElement("canvas");
  const gl = canvas.getContext("webgl");
  if (!gl) return true;
  const renderer = gl.getParameter(gl.RENDERER) || "";
  const maxTextureSize = gl.getParameter(gl.MAX_TEXTURE_SIZE) || 0;
  return /mali|adreno|powervr/i.test(renderer) || maxTextureSize < 4096;
})();

function updateLetterUniforms(elapsed, easedIntro) {
  const settledIntensity = THREE.MathUtils.smoothstep(easedIntro, 0.56, 1.0);

  for (const material of letterMaterials) {
    material.uniforms.uTime.value = elapsed;
    material.uniforms.uIntro.value = easedIntro;
    material.uniforms.uOpacity.value = THREE.MathUtils.lerp(0, 0.94, easedIntro);
    material.uniforms.uIntensity.value = material.uniforms.uBaseIntensity.value * (0.52 + settledIntensity * 0.48);
    material.uniforms.uLowQuality.value = isLowQuality ? 1.0 : 0.0;
  }
}
```

- [ ] **Step 6: Run verification script**

Run:

```bash
cd .worktrees/threejs-coming-soon && python3 scripts/verify-coming-soon.py
```

Expected: PASS — all new hooks (`NOISE_GLSL`, `vUv`, `uLowQuality`, all `effect*` functions) are now present.

- [ ] **Step 7: Serve and verify the scene still renders**

Run:

```bash
cd .worktrees/threejs-coming-soon && python3 -m http.server 4173 --bind 127.0.0.1
```

Open `http://127.0.0.1:4173/` in a browser. Expected: The scene renders identically to before — each letter pulses with the same simple sine wave, but now through the branching system. No visual regression.

---

### Task 3: Implement effectElectric — C Letter

**Files:**
- Modify: `index.html`

Fresnel-like rim glow, inspired by Godot rim/emission shaders. Edges of the letter glow brighter than the center.

- [ ] **Step 1: Replace the `effectElectric` stub with the real implementation**

Replace the `effectElectric` stub:

```glsl
vec4 effectElectric(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 2.0 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectElectric(vec3 base, vec2 uv, float t, float intensity) {
  float edgeX = smoothstep(0.0, 0.15, uv.x) * smoothstep(1.0, 0.85, uv.x);
  float edgeY = smoothstep(0.0, 0.15, uv.y) * smoothstep(1.0, 0.85, uv.y);
  float edge = 1.0 - edgeX * edgeY;

  float flicker = 0.7 + 0.3 * sin(t * 3.5 + uOffset * 2.0);
  float rim = edge * intensity * flicker;

  float pulse = 0.82 + 0.18 * sin(t * 1.8 + uOffset);
  vec3 rimColor = vec3(0.78, 0.97, 1.0);
  vec3 color = base * pulse + rimColor * rim * 0.55;

  return vec4(color, 1.0);
}
```

- [ ] **Step 2: Browser verify — C letter should have a glowing rim effect**

Open `http://127.0.0.1:4173/`. Expected: The "C" in "COMING" has a subtle cyan-white rim glow that flickers. The "C" edges appear brighter than the center.

---

### Task 4: Implement effectRipple — O Letter (1st)

**Files:**
- Modify: `index.html`

Liquid-like ripple distortion using UV sine waves, inspired by Godot wave/liquid shaders.

- [ ] **Step 1: Replace the `effectRipple` stub**

Replace:

```glsl
vec4 effectRipple(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 1.5 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectRipple(vec3 base, vec2 uv, float t, float intensity) {
  float ripple = sin((uv.x + uv.y) * 8.0 - t * 2.5) * 0.5 + 0.5;
  float caustic = smoothstep(0.3, 0.7, ripple) * intensity * 0.35;

  vec3 waterTint = vec3(0.75, 0.88, 1.0);
  float pulse = 0.85 + 0.15 * sin(t * 1.5 + uOffset);
  vec3 color = base * pulse * (0.88 + caustic) + waterTint * caustic * 0.4;

  return vec4(color, 1.0);
}
```

- [ ] **Step 2: Browser verify — first O should shimmer like water**

Expected: The first "O" in "COMING" has a liquid shimmer with subtle blue-white caustic highlights that ripple across the surface.

---

### Task 5: Implement effectScanline — M Letter

**Files:**
- Modify: `index.html`

Horizontal scanline bands that sweep across the letter, inspired by Godot scanline/hologram shaders.

- [ ] **Step 1: Replace the `effectScanline` stub**

Replace:

```glsl
vec4 effectScanline(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 1.8 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectScanline(vec3 base, vec2 uv, float t, float intensity) {
  float line = sin(uv.y * 40.0) * 0.5 + 0.5;
  line = smoothstep(0.4, 0.6, line);

  float sweep = fract(t * 0.3 + uOffset * 0.5);
  float sweepBand = 1.0 - smoothstep(0.0, 0.15, abs(uv.y - sweep));

  float shimmer = (1.0 - line * 0.3) + sweepBand * intensity * 0.6;

  vec3 color = base * shimmer;
  return vec4(color, 1.0);
}
```

- [ ] **Step 2: Browser verify — M should have horizontal scanline bands**

Expected: The "M" has faint horizontal scanline bands with a brighter sweep band moving vertically through the letter periodically.

---

### Task 6: Implement effectBeam — I Letter

**Files:**
- Modify: `index.html`

Vertical beam of light that pulses through the letter center, inspired by Godot beam/laser shaders.

- [ ] **Step 1: Replace the `effectBeam` stub**

Replace:

```glsl
vec4 effectBeam(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 2.2 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectBeam(vec3 base, vec2 uv, float t, float intensity) {
  float center = smoothstep(0.5, 0.0, abs(uv.x - 0.5));
  center = pow(center, 2.0);

  float pulse = 0.5 + 0.5 * sin(t * 2.5 + uOffset);
  float beam = center * intensity * pulse;

  float drift = sin(uv.y * 6.0 + t * 1.5) * 0.08;
  beam *= smoothstep(0.0, 0.15, abs(uv.x - 0.5 + drift));

  vec3 beamColor = vec3(0.9, 0.95, 1.0);
  vec3 color = base * (0.85 + beam * 0.5) + beamColor * beam * 0.4;

  return vec4(color, 1.0);
}
```

- [ ] **Step 2: Browser verify — I should have a vertical beam pulse**

Expected: The "I" has a vertical beam of light at its center that pulses brighter and fades rhythmically, with a slight horizontal drift.

---

### Task 7: Implement effectDissolve — N Letter (1st)

**Files:**
- Modify: `index.html`

Noise-based dissolution with an edge glow, directly porting the concept from Godot dissolve shaders. Edges of the letter appear to dissolve and glow.

- [ ] **Step 1: Replace the `effectDissolve` stub**

Replace:

```glsl
vec4 effectDissolve(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 1.4 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectDissolve(vec3 base, vec2 uv, float t, float intensity) {
  float noise = snoise(vec3(uv * 3.0, t * 0.4 + uOffset));

  float threshold = 0.5 - intensity * 0.15;
  float dissolve = smoothstep(threshold - 0.08, threshold + 0.08, noise);

  float edge = smoothstep(threshold - 0.08, threshold - 0.02, noise)
             * smoothstep(threshold + 0.12, threshold + 0.02, noise);

  vec3 edgeColor = vec3(1.0, 0.55, 0.15);
  vec3 color = base * dissolve + edgeColor * edge * intensity * 0.7;

  return vec4(color, dissolve);
}
```

Note: This effect outputs a varying alpha via `dissolve` instead of `1.0`. The letter partially dissolves at its edges.

- [ ] **Step 2: Browser verify — first N should have dissolve edges with orange glow**

Expected: The first "N" in "COMING" has noise-based dissolution at its edges with an orange glow at the dissolve boundary.

---

### Task 8: Implement effectChromatic — G Letter

**Files:**
- Modify: `index.html`

Offsets the R/G/B channels horizontally, creating a chromatic aberration wobble. Common post-processing effect in Godot shaders, adapted as a per-letter material effect.

- [ ] **Step 1: Replace the `effectChromatic` stub**

Replace:

```glsl
vec4 effectChromatic(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 1.6 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectChromatic(vec3 base, vec2 uv, float t, float intensity) {
  float wobble = sin(t * 1.5 + uOffset) * intensity * 0.025;

  float edgeX = smoothstep(0.0, 0.2, uv.x) * smoothstep(1.0, 0.8, uv.x);
  float edgeFactor = 1.0 - edgeX;

  float shift = (wobble + edgeFactor * 0.02) * (0.8 + 0.2 * sin(t * 3.0));

  float r = smoothstep(0.0, 0.15, uv.x + shift) * smoothstep(1.0, 0.85, uv.x + shift);
  float g = smoothstep(0.0, 0.15, uv.x) * smoothstep(1.0, 0.85, uv.x);
  float b = smoothstep(0.0, 0.15, uv.x - shift) * smoothstep(1.0, 0.85, uv.x - shift);

  float pulse = 0.85 + 0.15 * sin(t * 1.6 + uOffset);
  vec3 color = vec3(base.r * r, base.g * g, base.b * b) * pulse;

  return vec4(color, 1.0);
}
```

- [ ] **Step 2: Browser verify — G should show chromatic aberration wobble**

Expected: The "G" has a subtle chromatic aberration effect where the red and blue channels shift horizontally relative to the green channel, wobbling gently over time.

---

### Task 9: Implement effectSmoke — S Letter

**Files:**
- Modify: `index.html`

Uses noise to modulate opacity, creating a smoky drifting appearance. Inspired by Godot noise/smoke shaders.

- [ ] **Step 1: Replace the `effectSmoke` stub**

Replace:

```glsl
vec4 effectSmoke(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 1.3 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectSmoke(vec3 base, vec2 uv, float t, float intensity) {
  float drift = snoise(vec3(uv * 2.5 + vec2(t * 0.15, t * 0.08), t * 0.2 + uOffset));
  float detail = snoise(vec3(uv * 6.0 + vec2(-t * 0.1, t * 0.12), t * 0.35));

  float smoke = drift * 0.6 + detail * 0.4;
  smoke = smoothstep(-0.2, 0.6, smoke);

  float opacity = mix(0.65, 1.0, smoke) * intensity;
  float pulse = 0.85 + 0.15 * sin(t * 1.3 + uOffset);

  vec3 smokeTint = vec3(0.85, 0.87, 0.9);
  vec3 color = mix(base, smokeTint, smoke * 0.2) * pulse;

  return vec4(color, opacity);
}
```

Note: This effect outputs varying alpha for the smoky opacity.

- [ ] **Step 2: Browser verify — S should have smoky drifting opacity**

Expected: The "S" has a smoky, drifting appearance where parts of the letter fade and reappear with a subtle noise-based drift pattern.

---

### Task 10: Implement effectRing — O Letter (2nd)

**Files:**
- Modify: `index.html`

Expanding ring/radar pulse from the center, inspired by Godot pulse/radar shaders.

- [ ] **Step 1: Replace the `effectRing` stub**

Replace:

```glsl
vec4 effectRing(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 1.7 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectRing(vec3 base, vec2 uv, float t, float intensity) {
  vec2 center = vec2(0.5, 0.5);
  float dist = length(uv - center);

  float ring1 = abs(fract(dist * 4.0 - t * 0.8 + uOffset * 0.3) - 0.5) * 2.0;
  ring1 = pow(1.0 - ring1, 8.0);

  float ring2 = abs(fract(dist * 4.0 - t * 0.8 + 0.5 + uOffset * 0.3) - 0.5) * 2.0;
  ring2 = pow(1.0 - ring2, 8.0);

  float ringLight = (ring1 + ring2) * intensity * 0.5;

  vec3 ringColor = vec3(0.8, 0.92, 1.0);
  float pulse = 0.85 + 0.15 * sin(t * 1.7 + uOffset);
  vec3 color = base * pulse + ringColor * ringLight;

  return vec4(color, 1.0);
}
```

- [ ] **Step 2: Browser verify — second O should have expanding ring pulses**

Expected: The second "O" (in "SOON") has concentric ring pulses expanding outward from the center, like a radar sweep.

---

### Task 11: Implement effectMolten — O Letter (3rd)

**Files:**
- Modify: `index.html`

Animated gradient with noise-based heat distortion, inspired by Godot molten/lava shaders. The letter shifts between warm colors.

- [ ] **Step 1: Replace the `effectMolten` stub**

Replace:

```glsl
vec4 effectMolten(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 1.9 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectMolten(vec3 base, vec2 uv, float t, float intensity) {
  float heat = snoise(vec3(uv * 3.0, t * 0.5 + uOffset));
  heat = heat * 0.5 + 0.5;

  float flow = sin(uv.y * 5.0 + t * 1.2 + heat * 2.0) * 0.5 + 0.5;

  vec3 cool = vec3(1.0, 0.85, 0.63);
  vec3 hot  = vec3(1.0, 0.42, 0.1);
  vec3 bright = vec3(1.0, 0.95, 0.8);

  vec3 molten = mix(cool, hot, heat * intensity);
  molten = mix(molten, bright, flow * intensity * 0.3);

  float pulse = 0.85 + 0.15 * sin(t * 1.9 + uOffset);
  vec3 color = mix(base, molten, intensity * 0.5) * pulse;

  return vec4(color, 1.0);
}
```

- [ ] **Step 2: Browser verify — third O should have molten orange gradient**

Expected: The third "O" (final O in "SOON") shifts between warm orange and bright amber tones with noise-driven heat patterns.

---

### Task 12: Implement effectGlitch — N Letter (2nd)

**Files:**
- Modify: `index.html`

Random horizontal displacement and color splitting, inspired by Godot glitch shaders. Uses noise to trigger sporadic glitch bands.

- [ ] **Step 1: Replace the `effectGlitch` stub**

Replace:

```glsl
vec4 effectGlitch(vec3 base, vec2 uv, float t, float intensity) {
  float pulse = 0.88 + 0.12 * sin(t * 2.5 + uOffset);
  return vec4(base * pulse, 1.0);
}
```

With:

```glsl
vec4 effectGlitch(vec3 base, vec2 uv, float t, float intensity) {
  float trigger = snoise(vec3(0.0, t * 1.5, uOffset));
  float glitching = step(0.6, trigger) * intensity;

  float bandNoise = snoise(vec3(uv.y * 20.0, t * 8.0, 0.0));
  float band = step(0.5, bandNoise);

  float shift = band * glitching * 0.08 * sin(t * 15.0);

  float r = smoothstep(0.0, 0.15, uv.x + shift * 1.5)
          * smoothstep(1.0, 0.85, uv.x + shift * 1.5);
  float g = smoothstep(0.0, 0.15, uv.x)
          * smoothstep(1.0, 0.85, uv.x);
  float b = smoothstep(0.0, 0.15, uv.x - shift * 1.5)
          * smoothstep(1.0, 0.85, uv.x - shift * 1.5);

  vec3 glitchColor = vec3(r, g, b) * base;

  float flicker = 1.0 - glitching * 0.3 * (0.5 + 0.5 * sin(t * 30.0));
  float pulse = 0.85 + 0.15 * sin(t * 2.5 + uOffset);

  vec3 color = mix(base * pulse, glitchColor * flicker, glitching);

  return vec4(color, 1.0);
}
```

- [ ] **Step 2: Browser verify — final N should glitch sporadically**

Expected: The final "N" (in "SOON") exhibits sporadic glitch effects — horizontal displacement bands, color channel splitting, and brief flicker moments that come and go as noise triggers them.

---

### Task 13: Final Verification and Cleanup

**Files:**
- Read: `index.html`
- Read: `scripts/verify-coming-soon.py`
- Read: `CNAME`

- [ ] **Step 1: Run the verification script**

Run:

```bash
cd .worktrees/threejs-coming-soon && python3 scripts/verify-coming-soon.py
```

Expected output:

```
coming-soon splash verification passed
```

- [ ] **Step 2: Full browser verification**

Open `http://127.0.0.1:4173/`. Confirm:

- Scene renders on a black background
- `COMING SOON` text emerges from below with fade-in
- Each letter has a visually distinct effect:
  - C: electric rim glow
  - O (1st): liquid ripple shimmer
  - M: scanline bands with sweep
  - I: vertical beam pulse
  - N (1st): dissolve with orange edge glow
  - G: chromatic aberration wobble
  - S: smoky drifting opacity
  - O (2nd): expanding ring pulses
  - O (3rd): molten gradient
  - N (2nd): sporadic glitch
- Text remains readable — effects are restrained
- Camera drifts subtly
- Noise particle field rotates
- Resize works
- Reduced-motion mode works
- Fallback HTML is visible when JS/WebGL is disabled

- [ ] **Step 3: Confirm CNAME preserved**

Run:

```bash
cd .worktrees/threejs-coming-soon && python3 -c "from pathlib import Path; assert Path('CNAME').read_text().strip() == 'jevontimmons.com'; print('CNAME ok')"
```

Expected: `CNAME ok`

- [ ] **Step 4: Review git diff**

Run:

```bash
cd .worktrees/threejs-coming-soon && git diff -- index.html scripts/verify-coming-soon.py
```

Expected: Changes show the expanded shader system with all 10 effect functions, noise library, UV varying, and low-quality fallback. No changes to CNAME or unrelated files.

- [ ] **Step 5: Do not commit unless explicitly requested**

Per repository policy, only commit when the user asks.
