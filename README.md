<div align="center">

# Producer-Consumer Simulation

**A full-stack multithreaded pipeline simulator with drag-and-drop canvas, live visualization via SSE, and snapshot replay.**

[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

<sub>
<a href="#overview">Overview</a> &nbsp;·&nbsp;
<a href="#demo">Demo</a> &nbsp;·&nbsp;
<a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#design-patterns">Design Patterns</a> &nbsp;·&nbsp;
<a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
<a href="#running-locally">Run Locally</a>
</sub>

</div>

---

## Overview

Users build custom processing pipelines by placing queues and machines on an interactive canvas, connecting them with directed edges, and watching products flow through in real time. The backend handles all concurrency (thread-safe queues, multi-threaded machine workers, and guarded suspension) while the frontend renders the live state via Server-Sent Events.

---

## Demo

[Watch the demo video](Assets/Demo.mp4) · [Project Report](Report.pdf)

---

## Screenshots

<div align="center">
  <img src="Assets/screenshots/01-empty-canvas.png" width="49%" />
  <img src="Assets/screenshots/02-Running-Simulation.png" width="49%" />
  <img src="Assets/screenshots/03-Snapshots.png" width="49%" />
  <img src="Assets/screenshots/04-Replay-Mode.png" width="49%" />
</div>

---

## Features

| Feature | Description |
| :--- | :--- |
| Interactive Canvas | Drag-and-drop placement of queues and machines via Fabric.js |
| Real-Time Visualization | Products flow through the pipeline with live color-coded updates |
| Multi-Threaded Processing | Each machine runs in its own thread with configurable processing times |
| Server-Sent Events | Real-time state sync between backend and frontend |
| Snapshot and Replay | Save simulation states to disk and replay them (Memento Pattern) |
| Auto-Generated Products | Input generator produces color-coded products into Q0 automatically |

---

## Design Patterns

| Pattern | Where | Purpose |
| :--- | :--- | :--- |
| Producer-Consumer | `InputGenerator` → `Queue` → `MachineRunner` | Core simulation flow |
| Observer | `QueueObserver` / `QueueEventObserver` | Notify machines on product arrival, publish SSE events |
| Guarded Suspension | `MachineRunner.run()` | Machines `wait()` when input queues are empty, wake on `notify()` |
| Memento | `SimulationSnapshot` / `SnapshotService` | Save and restore complete simulation states |
| Strategy | Connection-based routing | Machines resolve input/output queues dynamically via connections |

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | Java 17, Spring Boot 3.4, Spring WebFlux (SSE), Spring MVC |
| Concurrency | ExecutorService (CachedThreadPool), ConcurrentHashMap, CopyOnWriteArrayList |
| Frontend | Angular 20, TypeScript, Fabric.js 7, RxJS, TailwindCSS |
| Build | Maven, Angular CLI |

---

## Running Locally

**Prerequisites:** Java 17+, Maven, Node.js 18+

**Backend**
```bash
cd backend
./mvnw spring-boot:run
```
API available at `http://localhost:8080`

**Frontend**
```bash
cd frontend
npm install
npm start
```
App available at `http://localhost:4200`

---

## How to Use

1. **Add Queues**: click "Add Queue", then place on canvas. Q0 is the auto-input source.
2. **Add Machines**: click "Add Machine", place processing nodes.
3. **Connect**: click "Connect", then click source then target to create a directed edge.
4. **Start**: click "Start". Products are auto-generated into Q0 every 2–2.5 seconds.
5. **Save Snapshots**: click "Save" to capture current state to disk.
6. **Replay**: browse saved snapshots and load any past state.
7. **Return to Live**: exit replay mode and restore the active session.

---

## Authors

Jana Rashed · Ahmed Sherif Abd El-Moniem · Mohamed Radwan · Yousef Walid · Nour El Atawy

---

<div align="center">
<sub>
<strong>Jana Rashed</strong> &nbsp;·&nbsp;
<a href="https://github.com/janamirashed">GitHub</a> &nbsp;·&nbsp;
<a href="https://www.linkedin.com/in/jana-rashed/">LinkedIn</a> &nbsp;·&nbsp;
<a href="https://janamirashed.github.io/my-portfolio/">Portfolio</a>
</sub>
</div>
