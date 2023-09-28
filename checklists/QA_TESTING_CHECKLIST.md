# 🧪 Quality Assurance (QA) & Testing Checklist

This QA checklist specifies manual and regression test scenarios to ensure stability, responsiveness, and zero-defect gameplay across desktop and mobile devices.

---

## 🕹️ 1. Core Controls & Input Tests

| Test ID | Test Scenario | Expected Outcome | Status |
| :--- | :--- | :--- | :--- |
| **INP-01** | Press <kbd>W</kbd> / <kbd>S</kbd> or <kbd>▲</kbd> / <kbd>▼</kbd> keys | Fighter moves vertically with smooth acceleration and clamping to canvas borders. | `PASS` |
| **INP-02** | Press <kbd>Space</kbd> / <kbd>J</kbd> to fire | Missile spawns and travels horizontally rightwards; ammo count decrements by 1. | `PASS` |
| **INP-03** | Fire all 6 rounds until empty | Auto-reload initiates; reload sound triggers; full magazine restores after $1.0\text{s}$. | `PASS` |
| **INP-04** | Press <kbd>R</kbd> with partial magazine | Manual reload begins immediately; prevents firing until reload completes. | `PASS` |
| **INP-05** | Press <kbd>Shift</kbd> (Quantum Dash) | Ship shifts forward $120\text{px}$ with after-images; enters $2.5\text{s}$ cooldown. | `PASS` |
| **INP-06** | Press <kbd>Q</kbd> / <kbd>E</kbd> at 100% Fury | Fury laser fires full screen; slow-motion activates; enemies vaporized in lane. | `PASS` |
| **INP-07** | Touch drag on mobile screen | Fighter smoothly moves to touched Y-coordinate without stutter or jump. | `PASS` |
| **INP-08** | Tap on-screen HUD buttons (Shoot, Reload, Dash, Overdrive) | Action triggers identically to keyboard shortcuts without input lag. | `PASS` |

---

## 💥 2. Combat & Collision Mechanics

| Test ID | Test Scenario | Expected Outcome | Status |
| :--- | :--- | :--- | :--- |
| **COL-01** | Player torpedo hits Scout UFO | UFO explodes with particle burst, audio plays, score $+100$, coins spawn. | `PASS` |
| **COL-02** | Player crashes directly into enemy UFO | Player loses 1 Life Heart; $1.5\text{s}$ flashing invulnerability activates. | `PASS` |
| **COL-03** | Enemy projectile hits Player with Hoverboard | Hoverboard absorbs hit and shatters with EMP blast; Player takes zero life damage. | `PASS` |
| **COL-04** | Player with 0 Lives gets hit | Game Over overlay appears immediately with accurate score, kills, coins. | `PASS` |
| **COL-05** | Player collects Gold Coin | Coin collected chime plays, current run coins $+1$, banked coins updated. | `PASS` |
| **COL-06** | Player collects Repair Kit at full HP | Sound plays, message shows "MAX HP", life hearts remain intact. | `PASS` |
| **COL-07** | Player collects Tactical Nuke | All on-screen UFOs and bullets explode immediately into coin drops. | `PASS` |

---

## 🧲 3. Power-Up Interactions

| Test ID | Test Scenario | Expected Outcome | Status |
| :--- | :--- | :--- | :--- |
| **POW-01** | Collect Hyper Rocket Jetpack | Speed $+100\%$, exhaust flame appears, rams enemies to death, lasts duration. | `PASS` |
| **POW-02** | Collect Super Coin Magnet | Cyan ring pulses, all coins on screen fly directly into player plane. | `PASS` |
| **POW-03** | Collect Triple Spread Cannon | Next shots fire 3 missiles in spread formation until timer expires. | `PASS` |
| **POW-04** | Collect Overclock Hangar upgrade | All active power-up timers extended by appropriate upgrade tier. | `PASS` |

---

## 🛠️ 4. Hangar Workshop & Persistence

| Test ID | Test Scenario | Expected Outcome | Status |
| :--- | :--- | :--- | :--- |
| **HNG-01** | Purchase Magazine upgrade with sufficient coins | Coins deducted; Mag size increases to 8; saved to `localStorage`. | `PASS` |
| **HNG-02** | Purchase upgrade with insufficient coins | Purchase blocked; button shows disabled styling and audio rejects. | `PASS` |
| **HNG-03** | Select different plane in Hangar | Plane sprite in gameplay updates immediately to selected craft. | `PASS` |
| **HNG-04** | Reload browser tab | Banked coins, selected ship, and upgrade levels persist flawlessly. | `PASS` |

---

## 🔊 5. Audio & Performance Stability

| Test ID | Test Scenario | Expected Outcome | Status |
| :--- | :--- | :--- | :--- |
| **AUD-01** | Toggle Mute button (<kbd>M</kbd> or HUD) | All BGM and sound effects mute/unmute instantly; icon updates. | `PASS` |
| **AUD-02** | Browser autoplay policy test | Audio engine resumes automatically upon first user click/touch gesture. | `PASS` |
| **PERF-01** | Continuous gameplay for 30 minutes | Frame rate remains solid at $60\text{ FPS}$; zero memory leak detected. | `PASS` |
| **PERF-02** | Pause game (<kbd>P</kbd> or <kbd>Esc</kbd>) | Game loop halts; entity updates stop; audio dims; resumes cleanly. | `PASS` |
