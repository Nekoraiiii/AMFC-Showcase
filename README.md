<div align="center">

# AMFC
### Advanced Modular FPS Combat Framework

**Roblox FPS programming · Paid client project · Closed-source portfolio showcase**

![Roblox](https://img.shields.io/badge/Platform-Roblox-20232A?style=flat-square)
![Luau](https://img.shields.io/badge/Language-Luau-008DDE?style=flat-square)
![Role](https://img.shields.io/badge/Role-Gameplay_Programmer-168A78?style=flat-square)
![Distribution](https://img.shields.io/badge/Distribution-Closed_Source-555555?style=flat-square)

</div>

---

[![Play AMFC on Roblox](https://img.shields.io/badge/PLAY_AMFC-ROBLOX-00A2FF?style=for-the-badge&logo=roblox&logoColor=white)](https://www.roblox.com/games/116378409104220/Advanced-Modular-FPS-Combat-System)

## Playable Demonstration

Experience AMFC directly on Roblox. Test advanced gunplay,
recoil, weapon customization, procedural animations,
movement mechanics and customizable settings.

This demonstration showcases the scripting and systems
developed for a paid client project. The complete source
code is not publicly distributed.

## Overview

AMFC is a modular first-person shooter combat framework developed for a paid Roblox client project. My role was scripting and systems programming, with an emphasis on responsive weapon handling, maintainable architecture, server-authoritative combat and multiplayer networking.

This repository is a portfolio showcase of my programming work, not a distribution of the paid product. The complete implementation, editable Roblox place, proprietary assets and private development history are intentionally excluded.

<!-- OPTIONAL: If the client permits public access, replace this comment with [Play the Roblox demonstration](YOUR_APPROVED_ROBLOX_URL). -->

## My contribution & asset credits

| Area | Contribution / source |
| --- | --- |
| Gameplay and framework programming | My scripting and systems implementation in Luau |
| Networking, combat validation and prediction | My programming work |
| Weapon animation and presentation logic | My scripting work |
| Gunsmith, HUD and settings functionality | My scripting, integration and UI behavior |
| Weapon model | Provided by the client |
| UI design and visual assets | Provided by the client; I scripted their functionality |
| Sound effects | Sourced from Roblox Toolbox / Creator Store; not original audio authored by me |

I do not claim authorship of the client-provided model, UI designs or third-party audio. This showcase is intended to demonstrate the programming behind those assets. See [credits and distribution notice](NOTICE.md).

## Video showcase

The following sections are reserved for approved demonstration recordings. Each video focuses on a different aspect of the implementation.

### 01 — Studio file structure & framework organization

A walkthrough of the Roblox Studio hierarchy, showing how client controllers, server services, shared systems, assets and test modules are organized and managed. The recording is intended to demonstrate project organization without exposing private source code.

https://github.com/user-attachments/assets/0f334d9e-65f7-4cea-9e8d-010e9d97993d

### 02 — Gunsmith interface & weapon customization

Demonstrates attachment selection, weapon preview, stat updates and the integration of attachment configurations into weapon behavior. The UI and model were supplied by the client; my contribution is the underlying functionality and integration.

https://github.com/user-attachments/assets/9622e317-c653-4d5a-bdc9-b66c57846744

### 03 — Settings interface & input customization

Demonstrates sensitivity sliders, input rebinding, aim and movement preferences, controller settings and accessibility options. Focuses on scripting the client-provided UI and connecting controls to gameplay systems.

https://github.com/user-attachments/assets/ef3f1de1-bfb8-4b1f-ae25-1b19ef5341a1

### 04 — Recoil & gunplay testing

Demonstrates vertical and horizontal recoil, mouse compensation, aiming down sights, firing modes, spread behavior and recovery during practical shooting tests.

https://github.com/user-attachments/assets/76b0c6da-500b-4718-9be9-9d193745bc77

### 05 — Gameplay & combat demonstration

Demonstrates firing, reloading, weapon inspection and others.

https://github.com/user-attachments/assets/6fcf1943-2c35-4b05-ba14-c3b41801235e

## Technical highlights

| System | Implementation focus |
| --- | --- |
| Combat | Server-authoritative ammunition, damage and shot validation |
| Gunplay | Spring-based recoil, movement-dependent spread and precise ADS |
| Networking | Shot prediction, action presentation prediction, reconciliation and lag compensation |
| Weapon handling | Tactical and empty reloads, interruption, inspection, equip and holster |
| Animation | Procedural first-person presentation and inverse kinematics |
| Gunsmith | Six attachment categories; 288 possible configurations |
| Presentation | Spatial audio integration, muzzle flash, smoke, tracers, shell ejection and impacts |
| Player controls | Configurable inputs, sensitivity, controller support and accessibility |
| Code organization | Modular client, server and shared systems; automated test coverage |

## Architecture at a glance

```mermaid
flowchart LR
    I[Player input] --> C[Client presentation]
    I --> N[Network requests]
    N --> S[Authoritative server]
    S --> R[State and combat results]
    R --> C
    D[Shared definitions] --> C
    D --> S
```

Immediate local presentation reduces perceived input delay, while the server remains responsible for authoritative gameplay decisions. The diagram is conceptual and deliberately omits implementation details belonging to the paid product.

## Testing and validation

- Seven completed development phases.
- 643 passing entries in an earlier combined server, client and security regression.
- 17/17 isolated Gunsmith tests passed.
- 12/12 isolated action prediction and reconciliation tests passed.

These are recorded results from separate development-stage runs (672 cumulative passing entries), not a claim that 672 unique tests passed in one final integrated release run. See [testing notes](docs/TEST_RESULTS.md) for scope and limitations.

## Tools and technologies

Luau · Roblox Studio · Rojo · Visual Studio Code · Git

## Documentation

- [Architecture overview](docs/ARCHITECTURE.md)
- [Feature breakdown](docs/FEATURES.md)
- [Testing and validation](docs/TEST_RESULTS.md)
- [Controls and settings](docs/CONTROLS.md)
- [Asset attribution and distribution](NOTICE.md)

## Distribution

AMFC is a paid, closed-source client product. No framework source code, editable Roblox project, original client assets or audio files are provided in this repository. This repository exists solely to showcase the programming work through approved media and high-level technical documentation.

No permission to redistribute or reuse the private product or its assets is granted here. All third-party and client-provided materials remain subject to their respective ownership, agreements and licenses.
