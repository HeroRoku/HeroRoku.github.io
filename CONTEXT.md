# Portfolio Website Context

This is the GitHub Pages repository for `jevontimmons.com`. The root is the routing layer.

## Task Routing

| Task Type | Go To | Description |
|-----------|-------|-------------|
| Edit the live public site | `master` branch, `index.html` | Current deployed page at jevontimmons.com |
| Work on the Three.js rebuild | `feature/threejs-coming-soon` worktree at `.worktrees/threejs-coming-soon/` | Coming-soon splash and shader sandbox |
| Review the rebuild plan | `docs/superpowers/plans/2026-05-06-threejs-coming-soon.md` | Task-by-task implementation checklist |
| Review the visual/design spec | `docs/superpowers/specs/2026-05-06-threejs-coming-soon-design.md` | Scene direction, architecture, future shader path |
| Add or convert a font | `assets/fonts/` | Drop `.typeface.json` here for Three.js TextGeometry |

## Active Projects

| Project | Branch / Location | Current Stage |
|---------|-------------------|---------------|
| Live portfolio | `master` (2.0 on `site-2.0`) | Deployed — 2.0 is a hand-built single page (index.html + assets/site.css), no jQuery, no build step |
| Three.js coming-soon splash | `feature/threejs-coming-soon` | In progress — per-letter ShaderMaterial scene, unstaged |

## Long-Term Vision

This site is the interactive layer of a larger portfolio strategy.

```text
Phase 1  →  Three.js coming-soon splash (in progress)
Phase 2  →  Three.js shader sandbox — learn GLSL, port Godot shaders from godotshaders.com
Phase 3  →  Godot 4 web export — interactive resume embedded as a WebAssembly app
```

Phase 2 treats the Three.js scene as a live GLSL lab. Godot uses its own shading language
(close to GLSL but not identical); the plan is to port shaders from godotshaders.com into
Three.js `ShaderMaterial` to learn the concepts, then re-apply them natively in Godot once
the webapp phase begins.

## Architecture

```text
jevontimmons.com (GitHub Pages)
├── CONTEXT.md              ← you are here
├── CNAME                   ← jevontimmons.com domain binding
├── index.html              ← deployed page (master) / splash (feature branch)
├── assets/
│   └── fonts/              ← Three.js typeface JSON goes here
├── docs/
│   └── superpowers/
│       ├── plans/          ← implementation plans
│       └── specs/          ← design and visual specs
└── .worktrees/
    └── threejs-coming-soon/ ← active rebuild worktree
```

## Operating Rules

1. `master` is always deployable — it is the live public site.
2. Shader experiments and rebuilds live in `feature/threejs-coming-soon` until ready to ship.
3. `.superpowers/` is gitignored — brainstorm artifacts stay local.
4. Commit to `master` only when explicitly requested.
