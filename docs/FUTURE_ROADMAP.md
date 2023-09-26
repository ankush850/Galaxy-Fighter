# 🔭 Galaxy Fighter - Future Roadmap & Evolution (v2.1 - v5.0)

> **Document Version**: 2.0.0  
> **Horizon**: 2026 - 2028  
> **Strategic Goal**: Evolving Galaxy Fighter from a single-player web/mobile arcade title into an ecosystem with real-time multiplayer dogfights, WebGL shader rendering, custom ship builders, and multi-platform native distribution.

---

## 🗺️ 1. Multi-Phase Roadmap Overview

```mermaid
timeline
    title Galaxy Fighter Strategic Roadmap
    Phase 2.1 : Dynamic Particle Engine 2.0 : Adaptive Audio & Radio Chatter : Boss Phase Alarms
    Phase 3.0 : Custom Ship Painter : Interchangeable Loadouts : Boss Rush Gauntlet : Daily Challenge Mutators
    Phase 4.0 : WebSocket Real-Time Co-Op : 1v1 PvP Dogfights : Cloud Cross-Save : Global High-Score Leaderboards
    Phase 5.0 : WebGL / WebGPU 3D Shaders : Google Play Store Release : Apple App Store PWA : Steam Desktop Port
```

---

## 🚀 Phase 2.1: Polish, Aesthetics & Audio Overhaul (Near-Term)

### 1. Dynamic Particle Engine 2.0
- **Warp Speed Light Streaks**: Particle lines stretching across the X-axis during Hyper Rocket and Quantum Dash.
- **Directional Smoke Puffs**: Emitters on damaged enemy UFOs indicating low HP ($< 30\%$).
- **Chromatic Aberration Screen Flash**: Brief RGB channel shift on Tactical Nuke detonation.

### 2. Audio & Radio Chatter
- **Dynamic BGM Stem Mixing**: Layered audio stems where percussion and bass synth intensify during boss encounters and low-health emergencies.
- **Voice Radio Chatter**: Procedural / synthesized radio comms ("*Warning: Mothership Core Detected*", "*Overdrive Ready*", "*Sector Secured*").
- **Stereo Spatial Panning**: Projectiles on top/bottom lanes panned left/right in Web Audio stereo panner nodes.

---

## ⚡ Phase 3.0: Customization, Loadouts & Boss Rush (Medium-Term)

### 1. Custom Ship Painter & Decal Editor
- **Hull Color Tinting**: Real-time canvas pixel tinting allowing custom fuselage and wing colors.
- **Custom Decals**: Unlockable wing insignias, ace stripes, and neon glow underglows.
- **Engine Thruster FX**: Selectable thruster trails (Solar Flare, Dark Matter, Rainbow Plasma).

### 2. Modular Weapon Loadouts
- **Secondary Weapon Slot**:
  - *Homing Micro-Missiles*: 4 small autonomous tracking missiles.
  - *EMP Pulse*: Short-range defensive burst disabling enemy firing for $3.0\text{s}$.
  - *Continuous Beam Laser*: Hold-to-fire direct thermal beam.

### 3. Boss Rush & Challenge Modes
- **Boss Rush Gauntlet**: Continuous sequential boss battles against escalating Dreadnought variants with global completion time rankings.
- **Daily Mutators**: Daily refreshed game modifiers (e.g., *Double Speed Enemies*, *1-Hit Sudden Death*, *Infinite Ammo*, *Gravity Inversion*).

---

## 🌐 Phase 4.0: Real-Time Multiplayer & Cloud Ecosystem (Long-Term)

### 1. Real-Time Multiplayer Architecture

```mermaid
sequenceDiagram
    autonumber
    actor Player1 as Player 1 (Host)
    participant WS as WebSocket Relay Server
    actor Player2 as Player 2 (Client)

    Player1->>WS: Create Room / Matchmake
    Player2->>WS: Join Room
    WS-->>Player1: Peer Connected
    WS-->>Player2: Peer Connected

    loop 60Hz Game Tick
        Player1->>WS: Send Delta State (Position, Projectiles, Power-ups)
        WS->>Player2: Broadcast Peer State
        Player2->>WS: Send Delta State
        WS->>Player1: Broadcast Peer State
    end
```

- **Co-op 2-Player Campaign**: Fly shoulder-to-shoulder with a teammate against doubled alien armadas and hyper-charged bosses.
- **1v1 PvP Dogfight Arena**: Split-lane combat race where kills send obstacle hazards and drone swarms into the opponent's screen.
- **Network Sync**: WebSockets with client-side interpolation and dead reckoning for smooth $60\text{ FPS}$ remote rendering.

### 2. Cloud Persistence & Global Leaderboards
- **Global Leaderboards**: Fast Redis/PostgreSQL backend ranking top scores across Daily, Weekly, and All-Time categories.
- **Cloud Save Syncing**: Seamless cross-device progression sync between Browser, Android, and Desktop versions.

---

## 🌟 Phase 5.0: Next-Gen WebGL Engine & Multi-Platform Publishing

### 1. WebGL 2.0 / WebGPU Renderer
- **Post-Processing Pipeline**: Bloom glows on plasma lasers, heat distortion behind thrusters, and dynamic screen shake.
- **Dynamic 3D Lighting**: Point lights emitted by torpedoes and laser beams illuminating parallax space background nebula clouds.

### 2. App Store & Platform Releases
- **Google Play Store**: Native APK packaged with Google Play Games Services for achievements and cloud saves.
- **Apple App Store**: WebAPK / Capacitor iOS wrapper for native iPhone and iPad execution.
- **Steam & itch.io**: Desktop build packaged via Tauri / Electron with full gamepad (Xbox/PlayStation) support.
