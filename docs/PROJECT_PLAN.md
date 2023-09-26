# 📋 Galaxy Fighter - Master Project Plan

> **Document Version**: 2.0.0  
> **Status**: Active / Production Master Plan  
> **Engine**: HTML5 Canvas 2D / Web Audio / PWA / Android Studio (Capacitor & WebAPK)

---

## 🎯 1. Executive Summary & Vision

**Galaxy Fighter** is an arcade space shooter built with modern web technologies, offering native cross-platform gameplay with **zero external runtime dependencies**. The game combines classic side-scrolling shoot-'em-up (shmup) mechanics with modern arcade progression inspired by titles like *Subway Surfers* (temporary high-impact power-ups, coin collecting, permanent workshop upgrades, and responsive mobile touch steering).

### Core Pillars
1. **Zero-Lag Tactility**: 60 FPS deterministic game loop with sub-millisecond input responsiveness on both keyboard and mobile touch.
2. **Arcade Adrenaline**: Hyper Rocket jetpacks, Cosmic Hoverboards, screen-clearing tactical nukes, and slow-motion Fury Overdrive lasers.
3. **Deep Progression**: Multi-sector galactic campaign, infinite scaling survival mode, 5 playable aircraft, and a 4-tier permanent Hangar Workshop.
4. **Universal Portability**: Instant browser loading ($< 1.2\text{s}$), offline-first PWA caching, Dockerized micro-service hosting, and native Android Studio APK compilation.

---

## 🏗️ 2. Architectural Architecture & Tech Stack

```mermaid
graph TD
    subgraph Client Layer
        A[HTML5 Canvas 2D Engine] --> B[Game Loop & Physics]
        A --> C[Subway Surfers Power-up System]
        A --> D[Fury Overdrive & Ballistics]
        E[Web Audio API Engine] --> F[Procedural Sound Synthesis]
        G[DOM HUD & Glassmorphic UI] --> H[Touch & Keyboard Input Pipeline]
    end

    subgraph Platform & Runtime
        B --> I[Service Worker Offline Cache - PWA]
        B --> J[Native Android Studio WebAPK Bridge]
        B --> K[Local Node.js HTTP Server]
    end

    subgraph Data & Persistence
        B --> L[LocalStorage State Manager]
        L --> M[Banked Coins & Hangar Upgrades]
        L --> N[Trophies & High Scores]
    end
```

### Technology Matrix
- **Core Execution**: Vanilla JavaScript (ES6+), zero runtime external dependencies.
- **Renderer**: HTML5 Canvas 2D Context with offscreen rendering, delta-time normalization, and parallax starfields.
- **Audio Synthesis**: Web Audio API oscillator/gain synthesis with HTML5 Audio streaming fallback.
- **Styling**: Vanilla CSS3 glassmorphism with backdrop filters, CSS Grid/Flexbox layouts, and GPU-accelerated transitions.
- **Offline & Distribution**: W3C Service Worker (`sw.js`), Web App Manifest (`manifest.json`), Node.js 18+ HTTP server (`server.js`), Docker (`Dockerfile`), and Android SDK 34 (`android/`).

---

## 📅 3. Project Milestones & Lifecycle

```mermaid
gantt
    title Galaxy Fighter Project Lifecycle
    dateFormat  YYYY-MM-DD
    section Phase 1 (Foundation)
    Core Engine & Canvas Pipeline       :done, 2026-01-01, 2026-02-15
    Basic Combat & Flight Controls      :done, 2026-02-16, 2026-03-31
    section Phase 2 (Production 2.0)
    Subway Power-Ups & Hangar Workshop  :done, 2026-04-01, 2026-06-15
    4 Sector Maps & Mothership Boss     :done, 2026-06-16, 2026-07-31
    Android Native Studio & PWA         :done, 2026-08-01, 2026-08-29
    section Phase 3 (Expansions)
    Ship Painter & Boss Rush Mode       :active, 2026-09-01, 2026-11-30
    section Phase 4 (Multiplayer)
    WebSockets Real-time Co-op & PvP    :2026-12-01, 2027-02-28
    section Phase 5 (Next-Gen)
    WebGL Shaders & Native Stores       :2027-03-01, 2027-06-30
```

---

## 🎲 4. Core Mechanics & Design Specifications

### 4.1. Aircraft Fleet & Flight Mechanics
- **Player Speed**: Base $7.5\text{ px/frame}$, dynamically scaled by Ion Thruster upgrades ($+15\%, +30\%, +45\%$).
- **Direct Touch Steering**: 1:1 finger tracking across canvas viewport with smooth lerping.
- **Quantum Warp Dash**: $120\text{px}$ instant phase dodge with $0.6\text{s}$ invulnerability and $2.5\text{s}$ recharge timer.

### 4.2. Ballistics & Tactical Magazine
- **Magazine Capacity**: 6 rounds base ($+2$ per Expanded Mag upgrade tier up to 10).
- **Reload Dynamics**: $1.0\text{s}$ duration with auto-reload on empty and manual reload (<kbd>R</kbd>).
- **Fury Overdrive**: Screen-wide continuous laser beam ($1280\text{px}$) with $55\%$ enemy slow-motion for $4.0\text{s}$.

### 4.3. Power-Up Balance
1. **Hyper Rocket**: $+100\%$ speed, invulnerability, enemy ramming, coin suction ($6\text{s} + \text{bonus}$).
2. **Cosmic Hoverboard**: Absorbs 1-2 fatal crash hits, triggers EMP shockwave upon destruction.
3. **Super Coin Magnet**: $900\text{px}$ radius coin suction ($12\text{s} + \text{bonus}$).
4. **Triple Spread Cannon**: 3-way multi-lane projectile spread ($10\text{s} + \text{bonus}$).
5. **Tactical Nuke**: Immediate screen-wide vaporization of all active hostiles and hazards.
6. **Hull Repair Kit**: Restores $+1$ Life Heart immediately.

---

## 🛡️ 5. Risk Assessment & Mitigation Strategy

| Risk Category | Potential Impact | Severity | Mitigation Strategy Implemented |
| :--- | :--- | :--- | :--- |
| **Mobile Browser Autoplay Policy** | Audio failing to start on load | Medium | `AudioContext` automatically resumes on first user touch/tap gesture. |
| **Frame Drops on Low-End Devices** | Physics stuttering / clipping | High | Delta-time physics normalization + strict entity culling bounds. |
| **State Loss on Browser Clear** | Player losing banked coins | Low | Validated `localStorage` schema with versioning and fallback defaults. |
| **Aspect Ratio Distortion on Mobile** | HUD cut off or stretched | Medium | Responsive CSS viewport wrapper maintaining 16:9 canvas ratio with letterboxing. |
| **Path Traversal on Self-Hosted Node** | Unauthorized file reading | Critical | Strict path prefix checking (`filePath.startsWith(__dirname)`) in `server.js`. |
