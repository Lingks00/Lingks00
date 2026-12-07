<div align="center">

<img src="../assets/portal-world/logo.svg" alt="Portal World logo" width="80" />

# Portal World

**A Three.js 3D hub world: walk an animated avatar around a floating island and step through portals into games.**

A browser-based game portal built on a modular engine: a character state machine, four switchable camera modes with smooth transitions, and interactive portals that link out to playable games.

![Three.js](https://img.shields.io/badge/Three.js-r180-000000?logo=threedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?logo=webgl&logoColor=white)
![glTF](https://img.shields.io/badge/glTF-GLB%20models-87C540)

*Developed at **AInt Games** by **Lau Ling Kei**.*

🔒 *The source code is in a private repository. A code walkthrough is available on request.*

<img src="../assets/portal-world/third-person.png" alt="Third-person view of the avatar on the floating island at sunset" width="100%" />

<sub>Third-person camera: the avatar on the floating island, with the camera panel on the right.</sub>

</div>

---

## Contents

- [Overview](#overview)
- [Features](#features)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Controls](#controls)
- [Tech stack](#tech-stack)

---

## Overview

Portal World is the **3D lobby** for a collection of browser games. Instead of a menu, players get an avatar in a small open world: they walk, run or dance across a floating island and **click a portal to enter a game**.

The interesting part is the engine underneath. It's a small, modular framework on top of Three.js, with an `Experience` orchestrator, a **finite-state machine** driving character animation, and a **camera controller** that switches between four distinct camera modes with eased transitions. Each portal is a self-contained component with its own hover, click and destination logic, so new games can be added as new portals.

---

## Features

| | |
|---|---|
| 🧍 **Animated avatar** | glTF character with idle / walk / run / dance states, blended with animation cross-fades |
| 🔁 **Character state machine** | Each state (`IdleState`, `WalkState`, `RunState`, `DanceState`) owns its enter / update / exit logic |
| 🎥 **Four camera modes** | Third-person follow, first-person, helicopter (orbiting overview) and free camera, each with its own distance and height limits |
| 🎬 **Smooth camera transitions** | Eased (cubic in-out) interpolation between camera modes instead of hard cuts |
| 🌀 **Interactive portals** | Raycast hover detection, emissive glow on hover, click effect, then redirect to the portal's game URL |
| 🏝️ **Environment** | Floating-island scene, cube-map skybox, real-time shadows |
| 🖱️ **Camera UI** | On-screen panel showing the active mode, mode buttons and keyboard shortcuts; can be minimised |
| 🧩 **Modular engine** | Orchestrator, game loop, renderer, event emitter and input kept in separate modules |

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="../assets/portal-world/helicopter.png" alt="Helicopter camera" /><br/><sub><b>Helicopter:</b> overview of the island, river and bridge</sub></td>
    <td width="50%"><img src="../assets/portal-world/first-person.png" alt="First-person camera" /><br/><sub><b>First person:</b> eye-level view toward the bridge</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="../assets/portal-world/free-camera.png" alt="Free camera" /><br/><sub><b>Free camera:</b> mouse-controlled orbit</sub></td>
    <td width="50%"><img src="../assets/portal-world/third-person.png" alt="Third-person camera" /><br/><sub><b>Third person:</b> default follow camera</sub></td>
  </tr>
</table>

---

## Architecture

```mermaid
flowchart TB
    M["main.js"] --> E["Experience<br/>(orchestrator)"]
    E --> R["Renderer<br/>WebGL, shadows"]
    E --> L["GameLoop<br/>requestAnimationFrame"]
    E --> ENV["Environment<br/>island, skybox, portal model"]
    E --> CC["CharacterController<br/>glTF + AnimationMixer"]
    E --> CAM["CameraController"]
    E --> P["Portal components<br/>raycast · hover · redirect"]
    E --> UI["CameraUI"]

    CC --> IN["CharacterInput<br/>WASD · Shift · Space"]
    CC --> SM["StateMachine"]
    SM --> S1["Idle"] & S2["Walk"] & S3["Run"] & S4["Dance"]

    CAM --> T["CameraTransition<br/>eased blends"]
    CAM --> C1["ThirdPerson"] & C2["FirstPerson"] & C3["Helicopter"] & C4["FreeCamera"]

    UI -. mode select .-> CAM
    L -. update(dt) .-> CC & CAM & P
```

Each frame, the `GameLoop` calls `update(delta)` on the character, the active camera mode and the portals. The character's state machine decides the animation from input, and the camera follows or orbits depending on its mode.

---

## Controls

| Input | Action |
|---|---|
| `W` `A` `S` `D` | Move |
| `Shift` | Run |
| `Space` | Dance (while standing still) |
| `1`–`4` | Helicopter / Free / First person / Third person |
| `Tab` | Cycle camera modes |
| Mouse | Orbit (free camera) · hover and click portals |

---

## Tech stack

| Layer | Technology |
|---|---|
| Rendering | Three.js (WebGL), GLTFLoader, CubeTextureLoader, OrbitControls |
| Animation | AnimationMixer with cross-fades, finite-state machine |
| Language | JavaScript (ES modules) |
| Tooling | Vite |
| Assets | glTF / GLB models, cube-map skybox |

---

<sub>© 2026 AInt Games Limited. All rights reserved. Screenshots and descriptions are shared for portfolio purposes only.</sub>

[← Back to profile](../README.md)
