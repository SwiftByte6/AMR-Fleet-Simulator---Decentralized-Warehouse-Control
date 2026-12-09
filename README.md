# AMR Fleet Simulator — Decentralized Warehouse Control

> **Swarm Intelligence for Autonomous Warehouses.** Peer-to-peer ESP-NOW task bidding, 2-step lookahead deconfliction, and interactive 2D/3D fleet simulation without a central scheduler.

![Next.js](https://img.shields.io/badge/Next.js-16.3.3-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19.2-149ECA?logo=react&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-2.11-24C8DB?logo=tauri&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-R3F-000000?logo=threedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-7.0-3178C6?logo=typescript&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-10+-F69220?logo=pnpm&logoColor=white)

Built with **Next.js 16**, **React 19**, **Tailwind CSS v4**, **Zustand**, **React-Konva**, **Three.js / React Three Fiber**, and **Tauri 2**. Design 2D/3D warehouse layouts, dispatch prioritized tasks, and observe multi-AMR fleets self-coordinate over a simulated **ESP-NOW** / Contract Net mesh (`SimulatedP2PNetwork` + `SimulatedEspNowTransport`) with dynamic A* pathfinding, cooperative sidestepping, automated battery/charger routing, and peer-to-peer task handover on failure.

## Demo

<video src="./docs/demo.mp4" controls muted playsinline width="100%"></video>

### Screenshots

<img width="956" alt="3D Warehouse Overview Camera with Multi-AMR Navigation" src="./docs/demo1.png" />

<img width="956" alt="1st-Person Robot POV Mode Navigating Warehouse Aisles" src="./docs/demo2.png" />

## Key Highlights

- **2D & 3D Dual-Mode Workspace:** Figma-style 2D canvas (`Space` hold-to-pan, middle-mouse drag, WASD/Arrows, `Ctrl +/-/0`, `Shift 1/0`, `20px` grid snap) paired with a React Three Fiber 3D warehouse supporting GLTF robot/machinery assets, sensor overlays, and **Overview / Follow / 1st-Person Robot POV** camera modes.
- **Decentralized P2P & Virtual ESP-NOW Mesh:** Priority-gated Contract Net task bidding (`URGENT` → `NORMAL` → `LOW`), deterministic virtual ESP32 MAC addressing (`30:AE:A4:01:00:XX`), per-robot isolated communication logs, and an in-app **P2P Lab** for executing 8 built-in protocol & end-to-end test suites.
- **Zero Stop-and-Wait Collision Avoidance:** Iterative 2-step lookahead trajectory arbitration (`CollisionCoordinator`), priority-weighted yielding, reactive deconflicted A* detours (`findDeconflictedPathAStar`), adjacent docking completion, and cooperative `YIELD_REQUEST` sidestepping for idle peers.
- **Fault Tolerance & Charging Automation:** Peer-to-peer task handover (`FailureRecoveryManager` & `TaskHandoverManager`) during `OFFLINE` / `ERROR` / `COMMUNICATION_LOST` events, plus automated low-battery charger dispatch.
- **Live Analytics & Scenario Pipeline:** Recharts dashboards across **Fleet Throughput**, **Task Latency** (vs. traditional stop-and-wait baseline), **P2P Messages**, and **Collision Avoidance**, along with CSV/JSON task batch import (`demo_tasks.csv`) and scenario JSON import/export.

## Local Setup

Prerequisites: **Node.js 20+**, **pnpm 10+**, and **Rust & Cargo** with Visual Studio C++ Build Tools (required only for native Tauri 2 desktop builds).

```powershell
pnpm install
```

Start in browser or native desktop mode:

```powershell
# Web simulator at http://localhost:3000
pnpm dev

# Native Tauri 2 desktop window
pnpm tauri:dev
```

Build production artifacts:

```powershell
# Static Next.js export (outputs to out/)
pnpm build

# Native Windows desktop bundle (.exe / .msi)
pnpm tauri:build
```

## Verification

```powershell
pnpm exec tsc --noEmit
pnpm build
```

- **In-App Test Runner:** Open **Robots → P2P Lab** inside the simulator to run all 8 built-in suites (`CollisionAvoidance`, `TaskAnnouncement`, `TaskBidExchange`, `TaskConsensus`, `TaskDelete`, `StatusThrottle`, `DecentralizedAllocationEndToEnd`, and `ChargingSystem`).
- **Simulation Scripts:** Standalone validation scripts live under `scripts/` (`testCollision.ts`, `testCharging.ts`, `testEspNowSimulation.ts`).

## Documentation

- [Functional & technical overview](PROJECT_OVERVIEW.md)
- [Collision, interference & intersection checks](CI_checks.md)
- [Tauri desktop setup & build guide](setup.md)

## Contributors

- [Rohit Soneji](https://github.com/SwiftByte6)
- [Sukumar Sawant](https://github.com/Sukumarsawant)
- [urusashk](https://github.com/urusashk)
- [sohamnp06](https://github.com/sohamnp06)
- [Mubina](https://github.com/Mubina)
