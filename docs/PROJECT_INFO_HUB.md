# 🌐 Galaxy Fighter - Master Project Info Hub

Welcome to the **Galaxy Fighter Project Info Hub**. This document serves as the master navigation index and 360-degree knowledge repository connecting all architectural blueprints, game design documents, feature specifications, checklists, and deployment guides.

---

## 🗺️ Project Knowledge Map

```mermaid
mindmap
  root((Galaxy Fighter 2.0))
    Strategic Planning
      Master Plan [docs/PROJECT_PLAN.md]
      Implementation Status [docs/IMPLEMENTATION_STATUS.md]
      Future Roadmap [docs/FUTURE_ROADMAP.md]
    Checklists Hub
      Feature Checklist [checklists/FEATURE_CHECKLIST.md]
      QA Testing Checklist [checklists/QA_TESTING_CHECKLIST.md]
      Deployment Checklist [checklists/DEPLOYMENT_RELEASE_CHECKLIST.md]
      Security Audit [checklists/SECURITY_AND_PERFORMANCE_CHECKLIST.md]
      Future Milestones [checklists/FUTURE_MILESTONES_CHECKLIST.md]
    System Architecture
      System Overview [architecture/SYSTEM_OVERVIEW.md]
      Engine Pipeline [architecture/ENGINE_PIPELINE.md]
      ECS Architecture [architecture/ENTITY_COMPONENT_SYSTEM.md]
      Audio Synthesis [architecture/AUDIO_SYNTHESIS_ARCHITECTURE.md]
      Haptics & Input [architecture/INPUT_AND_HAPTICS_PIPELINE.md]
      Android Bridge [architecture/ANDROID_NATIVE_BRIDGE.md]
    Feature Specs
      Arcade Power-Ups [features/subway_powerups.md]
      Hangar Workshop [features/hangar_workshop.md]
      Fury Overdrive [features/fury_overdrive.md]
      4 Sector Maps [features/four_sector_campaign.md]
      Alien Boss [features/alien_mothership_boss.md]
```

---

## 📚 1. Strategic & High-Level Documentation

| Document | Purpose | Key Contents |
| :--- | :--- | :--- |
| [docs/PROJECT_PLAN.md](PROJECT_PLAN.md) | **Master Project Plan** | Project vision, technology stack, lifecycle milestones, gameplay mechanics, and risk mitigation. |
| [docs/IMPLEMENTATION_STATUS.md](IMPLEMENTATION_STATUS.md) | **Implementation Till Now** | Comprehensive technical audit of all 10 core subsystems currently running in production. |
| [docs/FUTURE_ROADMAP.md](FUTURE_ROADMAP.md) | **Future of this Project** | Roadmap from v2.1 to v5.0 including WebGL shaders, real-time multiplayer, and native app store publishing. |
| [docs/GAME_DESIGN.md](GAME_DESIGN.md) | **Game Design Document (GDD)** | Combat loops, entity balance tables, scoring curves, and level designs. |
| [docs/POWERUPS_GUIDE.md](POWERUPS_GUIDE.md) | **Power-Ups Guide** | Subway Surfers arcade power-up formulas, stacking rules, and tactical tips. |
| [docs/COMBAT_AND_BALANCE_FORMULAS.md](COMBAT_AND_BALANCE_FORMULAS.md) | **Balance Formulas** | Mathematical damage scaling, magazine formulas, and drop rates. |

---

## 🗂️ 2. Centralized Checklists Directory (`checklists/`)

| Checklist | Scope | Key Verification Areas |
| :--- | :--- | :--- |
| [checklists/README.md](../checklists/README.md) | **Checklists Hub** | Overview dashboard, status metrics, and quick execution guides. |
| [checklists/FEATURE_CHECKLIST.md](../checklists/FEATURE_CHECKLIST.md) | **Feature Verification** | Aircraft fleet, 4 sectors, endless mode, 7 power-ups, hangar upgrades, achievements. |
| [checklists/QA_TESTING_CHECKLIST.md](../checklists/QA_TESTING_CHECKLIST.md) | **QA & Test Cases** | Physics bounds, collision accuracy, touch drag, keyboard shortcuts, audio autoplay. |
| [checklists/DEPLOYMENT_RELEASE_CHECKLIST.md](../checklists/DEPLOYMENT_RELEASE_CHECKLIST.md) | **Production Deployment** | Node server, PWA offline cache, Android Studio APK build (API 34), Docker image. |
| [checklists/SECURITY_AND_PERFORMANCE_CHECKLIST.md](../checklists/SECURITY_AND_PERFORMANCE_CHECKLIST.md) | **Security & 60 FPS Audit** | Path traversal guards, memory leak tests, garbage collection, and delta-time safety. |
| [checklists/FUTURE_MILESTONES_CHECKLIST.md](../checklists/FUTURE_MILESTONES_CHECKLIST.md) | **Milestone Tasks** | Actionable implementation steps for upcoming roadmap phases. |

---

## 🏛️ 3. Technical Architecture Specifications (`architecture/`)

1. [architecture/SYSTEM_OVERVIEW.md](../architecture/SYSTEM_OVERVIEW.md) - High-level system architecture and component topology.
2. [architecture/ENGINE_PIPELINE.md](../architecture/ENGINE_PIPELINE.md) - 60 FPS tick cycle, rendering pipeline, and delta-time normalization.
3. [architecture/ENTITY_COMPONENT_SYSTEM.md](../architecture/ENTITY_COMPONENT_SYSTEM.md) - Entity lifecycle, memory pools, and collision subsystems.
4. [architecture/AUDIO_SYNTHESIS_ARCHITECTURE.md](../architecture/AUDIO_SYNTHESIS_ARCHITECTURE.md) - Dual Web Audio procedural synth & HTML5 streaming pipeline.
5. [architecture/INPUT_AND_HAPTICS_PIPELINE.md](../architecture/INPUT_AND_HAPTICS_PIPELINE.md) - Desktop keyboard, touch drag steering, and native haptic vibration bridge.
6. [architecture/STATE_MACHINE_AND_SECTORS.md](../architecture/STATE_MACHINE_AND_SECTORS.md) - Finite State Machine (FSM) managing sector progression and game states.
7. [architecture/ANDROID_NATIVE_BRIDGE.md](../architecture/ANDROID_NATIVE_BRIDGE.md) - Native Android Studio / Capacitor WebAPK architecture.
8. [architecture/FURY_OVERDRIVE_PIPELINE.md](../architecture/FURY_OVERDRIVE_PIPELINE.md) - Overdrive charge accumulation, matrix bullet-time, and laser vaporization.
9. [architecture/HANGAR_AND_PERSISTENCE_ARCHITECTURE.md](../architecture/HANGAR_AND_PERSISTENCE_ARCHITECTURE.md) - Storage schema, upgrade progression, and coin economy.
10. [architecture/ACHIEVEMENT_EVENT_BUS.md](../architecture/ACHIEVEMENT_EVENT_BUS.md) - Event-driven trophy milestones and toast notification triggers.
11. [architecture/SURVIVAL_WAVE_ENGINE.md](../architecture/SURVIVAL_WAVE_ENGINE.md) - Infinite wave difficulty scaling and boss rotation algorithms.

---

## 🚀 4. Deployment & Operations

| Guide | Target Platform | Description |
| :--- | :--- | :--- |
| [docs/DEPLOYMENT.md](DEPLOYMENT.md) | **Web & Docker** | Hosting via Node.js, Docker containers, and static CDNs (Vercel/Netlify). |
| [docs/ANDROID_PRODUCTION.md](ANDROID_PRODUCTION.md) | **Native Android APK** | Android Studio build steps, Gradle commands, and WebAPK installation. |
| [docs/CONTRIBUTING.md](CONTRIBUTING.md) | **Open Source & Contributing** | Contribution guidelines, code standards, and PR workflows. |
| [docs/API_AND_STATE_REFERENCE.md](API_AND_STATE_REFERENCE.md) | **Engine State Reference** | Global engine variables, constants, and data models. |
