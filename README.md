# Wingbeat Control Room — Portfolio Project

A SvelteKit-powered personal portfolio that doubles as a **mission-control interface** for Wingbeat MCP — my self-telemetry system for logs, habits, experiments, and creative work.

This repo serves two purposes:

1. **A public-facing portfolio site** showcasing projects, writing, and experiments.  
2. **A private control center** for visualizing and interacting with Wingbeat MCP data through 3D scenes and embedded Godot modules.

This README is the **foundation/bible** for the project. Any human or agent working on this repo should be able to understand the system from scratch.

---

## Table of Contents
1. [Project Overview](#1-project-overview)  
2. [Creative Direction](#2-creative-direction)  
3. [System Architecture](#3-system-architecture)  
4. [Wingbeat MCP Integration](#4-wingbeat-mcp-integration)  
5. [Key Features](#5-key-features)  
6. [Technical Stack](#6-technical-stack)  
7. [Project Structure](#7-project-structure)  
8. [Implementation Guidelines](#8-implementation-guidelines)  
9. [API Contracts](#9-api-contracts)  
10. [Development Setup](#10-development-setup)  
11. [Roadmap](#11-roadmap)  
12. [Contribution Notes](#12-contribution-notes)

---

# 1. Project Overview

**Wingbeat Control Room** is a personal portfolio designed as a **calm mission control center**. Instead of a static résumé site, the homepage renders a live **3D visualization** of my Wingbeat logs — each node representing a moment in my life, work, creativity, or habits.

The site is both:
- **A showcase of projects**, writing, experiments, and design philosophy.  
- **An interface to Wingbeat MCP**, allowing real-time interaction between the portfolio and my self-data.

Guiding principles:
- Clean structure  
- High signal, low noise  
- Thoughtful motion  
- Playful interaction without chaos  

---

# 2. Creative Direction

### North Star
> **A calm mission-control center for my brain — clean panels, floating data, and playful experiments.**

### Tone
- Thoughtful  
- Technical  
- Playful  

### Visual Language
- Modern editorial layout  
- Strong grids + bold color blocks  
- Subtle kinetic motion  
- Clean geometric shapes  
- A restrained, usable version of the “Bill Wurtz energy”  

### Interaction Style
- Scroll through “rooms” of the control center  
- Each section = a module  
- Interactions feel intentional and informative  

---

# 3. System Architecture

```
┌──────────────────────────────┐
│        Portfolio UI          │
│  (SvelteKit + Three.js)      │
└──────────────┬───────────────┘
               │
┌──────────────┴───────────────┐
│      Wingbeat Integration     │
│   (Self-telemetry tracker &   │
│    3D log visualization API)  │
└──────────────┬───────────────┘
               │
┌──────────────┴───────────────┐
│        Data Sources           │
│  Wingbeat MCP — existing API  │
│  Additional experimental data │
└──────────────────────────────┘
```

---

# 4. Wingbeat MCP Integration

Wingbeat MCP is my **self-telemetry system** — a structured log of:

- Habits  
- Daily thoughts  
- Work sessions  
- Game sessions  
- Creative notes  
- Events & experiments  

The portfolio integrates in two ways:

### A. Reading Data
The homepage consumes Wingbeat logs and turns them into a **3D map**.

### B. Writing Data
The site logs interactions back into Wingbeat:
- `page_view`  
- `log_node_clicked`  
- `project_viewed`  
- `writing_opened`  
- `godot_launched`  
- `godot_action`  

This makes the portfolio part of the telemetry loop.

---

# 5. Key Features

### ✔ 3D Log Cloud (Homepage)
A Three.js visualization of Wingbeat logs:
- Timestamp → position  
- Type → color  
- Magnitude → node size  
- Hover → tooltip  
- Click → log detail panel  

### ✔ Embedded Godot Experiment
A Godot 4 WebAssembly module that:
- Receives Wingbeat data via JS  
- Generates an interactive scene  
- Sends events back to Wingbeat MCP  

### ✔ Tracker / Watcher
A telemetry client sends:
- `page_view`  
- `log_node_clicked`  
- `godot_launched`  
- `project_viewed`  

### ✔ Project & Writing Modules
Editorial sections for:
- Projects  
- Case studies  
- Experiments  
- Writing  

---

# 6. Technical Stack

### Core
- **SvelteKit**  
- **Three.js** or **Threlte**  
- **Godot 4 WebAssembly**  
- **TypeScript**  
- **Tailwind (optional)**  

### Data
- **Wingbeat MCP API**  
- Local browser caching  

---

# 7. Project Structure

```
src/
  lib/
    wingbeat/
      client.ts        // API wrapper
      tracker.ts       // event logging
      types.ts         // WingbeatLog type
    components/
      LogCloud.svelte  // 3D visualization
      LogPanel.svelte  // detail drawer
      ProjectCard.svelte
      SectionHeader.svelte
  routes/
    +layout.svelte
    +layout.ts         // global tracking
    +page.svelte       // homepage

    projects/
      +page.svelte

    experiments/
      wingbeat-godot/
        +page.svelte   // Godot WASM embed

    writing/
      +page.svelte

    about/
      +page.svelte
```

---

# 8. Implementation Guidelines

### Styling
- Minimal, editorial, functional  
- One strong accent color  
- Strong typography  
- Subtle animations only  

### Three.js Rules
- Use instanced meshes for performance  
- Slow camera motion  
- Tooltip on hover  
- Side panel opens on click  

### Tracking Rules
- Non-blocking POST  
- Silent failure  
- `page_view` on route change  

### Godot Rules
- JS → Godot data bridge  
- Godot → JS event callbacks  
- Logs used to generate in-scene behavior  

---

# 9. API Contracts

### WingbeatLog Type
```ts
export type WingbeatLog = {
  id: string;
  timestamp: string; // ISO
  type: 'game' | 'work' | 'idea' | 'mood' | 'note' | 'other';
  title: string;
  summary?: string;
  tags: string[];
  magnitude?: number;
};
```

### Endpoints
```
GET /wingbeat/logs?limit=200
POST /wingbeat/events
```

All API logic is isolated in `src/lib/wingbeat/client.ts`.

---

# 10. Development Setup

### Install
```sh
pnpm install
```

### Run Dev Server
```sh
pnpm dev
```

### Environment Variables
Create `.env`:
```
VITE_WINGBEAT_BASE_URL=https://...
VITE_WINGBEAT_API_KEY=...
```

---

# 11. Roadmap

### MVP
- Homepage layout  
- Wingbeat API client  
- 3D log cloud visualization  
- Basic sections (Projects, Writing, About)  
- Global event tracker  
- Godot WASM interface  

### Phase 2
- Dark mode  
- Enhanced 3D layouts  
- Full case studies  
- Better Godot interactions  

### Phase 3
- Multi-room transitions  
- Live-updating log cloud  
- Public Wingbeat documentation  

---

# 12. Contribution Notes

### For human or agent contributors:
- Follow the documented structure  
- Keep code idiomatic SvelteKit + TypeScript  
- Preserve the clean/editorial aesthetic  
- Avoid chaotic animations or heavy libraries  
- All Wingbeat API usage stays inside `client.ts`  
- Document any new event types  

---
