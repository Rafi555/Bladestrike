# BladeStrike 3D

**A lightweight, cross-platform 3v3 tactical arena game combining Medieval combat, Firearms, and Cavalry battles—built to run smoothly in Google Chrome on both PC and Mobile.**

---

## Overview

**BladeStrike 3D** is a fast-paced, round-based tactical arena shooter and melee combat game inspired by *Counter-Strike* and *Mount & Blade*. Engineered as a single-file HTML5 + Three.js application with zero external image or audio assets, it is designed to be lightweight, responsive on budget Android phones, and ready to scale from offline bot matches to online multiplayer.

---

## Game Modes

1. **Medieval Mode**
   * **Weapons:** Broadsword (close-range melee slash) and Recurve Bow & Arrow (projectile with headshot multiplier).
   * **Defense:** Kite Shield with stamina management and **85% frontal damage blocking**.
2. **Firearms Mode**
   * **Weapons:** 12-round Pistol (accurate mid/long range) and 6-pellet Shotgun (high close-range burst).
   * **Mechanics:** Aim Down Sights (ADS) FOV zoom, bullet tracers, and timed reloading.
3. **Cavalry Mode**
   * **All-Mounted 3v3 Battles:** Every player and bot rides an articulated low-poly horse with momentum physics and gallop hoofbeats.
   * **Selectable Loadout:** Play Cavalry with either **Medieval** or **Firearms** weapons.
   * **Charge Bonus:** Slashing with a sword at full gallop deals boosted **Cavalry Charge** damage.

---

## Key Features

* **Third-Person Default + First-Person Toggle:** Play in over-the-shoulder Third-Person POV (with wall-collision camera zoom) or toggle to First-Person POV (`V` on PC / `📷` button on Mobile) anytime.
* **Level 1–10 Tiered AI Difficulty:**
  * **Levels 1–3 (Easy):** Relaxed reaction times and wider spread for warmups.
  * **Levels 4–6 (Medium):** Uses cover, raises shields reactively, and lands steady shots.
  * **Levels 7–9 (Hard):** Aggressive strafing, leads moving targets, and punishes openings.
  * **Level 10 (Master):** Sharp aim lead, flanking pushes, and tight shield timing.
* **Tactical 3v3 Round Loop:** First to 5 rounds, 90-second round timer, top-left 2D corner radar, kill feed, dynamic crosshair, and hitmarkers.
* **Procedural 3D & Audio:** Articulated low-poly characters, galloping horses, particle sparks, and Web Audio API sound effects—zero external media files required.
* **Multiplayer-Ready Architecture:** Cleanly decoupled `InputManager -> GameSimulation -> ThreeRenderer` pipeline so the simulation layer can be migrated to a server (e.g., WebSockets/Colyseus) without rewriting the game.

---

## Controls

### PC (Keyboard & Mouse)
* **Move:** `W` `A` `S` `D` or Arrow Keys
* **Look / Aim:** Free Mouse Movement (Pointer Lock)
* **Attack / Shoot:** `Left Click`
* **Shield / ADS Zoom:** `Right Click` (Hold)
* **Swap Weapon:** `1`, `2`, or `Mouse Scroll`
* **Quick Bow / Swap:** `F` or `Q`
* **Reload (Firearms):** `R`
* **Jump:** `Space`
* **Toggle 3rd / 1st Person Camera:** `V`
* **Pause / Settings:** `ESC`

### Mobile (Landscape Mode)
* **Move:** Dynamic Virtual Joystick (touch anywhere on the left half)
* **Aim:** Drag anywhere on the right half (with Sticky Aim slowdown over enemies)
* **Quick Arrow / Shoot:** Tap anywhere on the right half of the screen
* **Primary Attack:** Hold & Drag the right-side **Sword / Fire** button to track enemies while attacking, or use the upper-left **Fire** button
* **Auto-Fire (Simple Mode):** Toggle `🎯 AUTO` in the top-right HUD or Pause menu to fire automatically when your crosshair locks onto an enemy
* **Shield / ADS:** Hold or Tap-Toggle (configurable in Settings)

---

## How to Run

### Play in Browser (PC & Mobile Chrome)
1. Download or clone the repository.
2. Open `bladestrike.html` directly in **Google Chrome** (or serve it via any static host such as GitHub Pages, Netlify, or Vercel).
3. On mobile, rotate your phone to **Landscape Mode** and tap **PLAY ARENA**.

### Convert to Android APK
Because BladeStrike 3D is a pure HTML5/JS web application, it can be packaged into an offline Android `.apk` / `.aab` using **Capacitor** or **Apache Cordova**:
1. Download `three.min.js` (r128) locally into the project folder and update the `<script>` tag to point to the local file for 100% offline play.
2. Initialize a Capacitor project (`npx cap init` & `npx cap add android`).
3. Build and sign the APK in Android Studio.

---

## Tech Stack

* **Core:** HTML5, CSS3, Vanilla JavaScript (ES6+)
* **3D Engine:** Three.js (`r128`)
* **Audio:** Procedural Web Audio API

---

## Author & Contact

* **Developer:** SYED SAKIB AHMED
* **Phone:** +8801956372627