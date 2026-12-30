<div align="center">

# Producer-Consumer Simulation

[![CI](https://img.shields.io/github/actions/workflow/status/janamirashed/producer-consumer-app/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/janamirashed/producer-consumer-app/actions/workflows/ci.yml)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.4-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-20-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

<sub>
<a href="#demo"><b>Demo</b></a> &nbsp;·&nbsp;
<a href="#overview">Overview</a> &nbsp;·&nbsp;
<a href="#features">Features</a> &nbsp;·&nbsp;
<a href="#design-patterns">Design Patterns</a> &nbsp;·&nbsp;
<a href="#project-structure">Structure</a> &nbsp;·&nbsp;
<a href="#running-locally">Run Locally</a>
</sub>

</div>

---

A full-stack multithreaded pipeline simulator with a drag-and-drop canvas, live visualization via SSE, and snapshot replay.

## Overview

Users build custom processing pipelines by placing queues and machines on an interactive canvas, connecting them with directed edges, and watching products flow through in real time. The backend handles concurrency (thread-safe queues, multi-threaded machine workers, and guarded suspension) while the frontend renders live state updates over Server-Sent Events (SSE).

## Demo

<p align="center">
  <video src="assets/demo.mp4" poster="assets/screenshots/02-Running-Simulation.png" controls width="100%"></video>
</p>

<p align="center">
  <sub>Full recording: <a href="assets/demo.mp4">assets/demo.mp4</a> &nbsp;·&nbsp; Screenshots: <a href="assets/screenshots">assets/screenshots/</a> &nbsp;·&nbsp; Report: <a href="Report.pdf">Report.pdf</a></sub>
</p>

## Features

| Feature | Description |
| :--- | :--- |
| **Interactive Canvas** | Drag-and-drop placement of queues and machines via Fabric.js |
| **Real-Time Visualization** | Products flow through the pipeline with live color-coded updates |
| **Multi-Threaded Processing** | Each machine runs in its own thread with configurable processing times |
| **Server-Sent Events** | Real-time state sync between backend and frontend |
| **Snapshot and Replay** | Save simulation states to disk and replay them (Memento Pattern) |
| **Auto-Generated Products** | Input generator produces color-coded products into Q0 automatically |

## Design Patterns

| Pattern | Where | Purpose |
| :--- | :--- | :--- |
| **Producer-Consumer** | `InputGenerator` -> `Queue` -> `MachineRunner` | Core simulation flow |
| **Observer** | `QueueObserver` / `QueueEventObserver` | Notify machines on product arrival, publish SSE events |
| **Guarded Suspension** | `MachineRunner.run()` | Machines `wait()` when input queues are empty, wake on `notify()` |
| **Memento** | `SimulationSnapshot` / `SnapshotService` | Save and restore complete simulation states |
| **Strategy** | Connection-based routing | Machines resolve input/output queues dynamically via connections |

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Backend | Java 17, Spring Boot 3.4.1, Spring WebFlux (SSE), Spring MVC |
| Concurrency | `ExecutorService`, `ConcurrentHashMap`, `CopyOnWriteArrayList` |
| Frontend | Angular 20, TypeScript 5.9, Fabric.js 7, RxJS, Tailwind CSS |
| Testing & CI | JUnit 5, Maven, Angular CLI, GitHub Actions |

## Project Structure

<details>
<summary><b>View directory tree</b></summary>

```text
producer-consumer-app/
├── .github/workflows/
│   └── ci.yml                                # Backend Maven test workflow
├── assets/
│   ├── demo.mp4                              # Recorded demo video
│   └── screenshots/                          # UI screenshots
├── backend/
│   ├── src/main/java/                        # Simulation engine, SSE, snapshots, controllers
│   ├── src/test/java/                        # JUnit 5 tests
│   └── pom.xml
├── frontend/
│   ├── src/app/
│   │   ├── components/
│   │   ├── models/
│   │   └── services/
│   └── package.json
└── Report.pdf
```

</details>

## Running Locally

**Prerequisites:** Java 17+, Maven, Node.js 18+

```bash
# Backend (http://localhost:8080)
cd backend
./mvnw spring-boot:run

# Run backend tests
./mvnw test

# Frontend (http://localhost:4200)
cd frontend
npm install
npm start
```

## How to Use

1. **Add Queues:** click "Add Queue", then place on canvas. `Q0` is the auto-input source.
2. **Add Machines:** click "Add Machine", then place processing nodes.
3. **Connect:** click "Connect", then click source and target to create a directed edge.
4. **Start:** click "Start". Products are auto-generated into `Q0` every 2 to 2.5 seconds.
5. **Save Snapshots:** click "Save" to capture current state to disk.
6. **Replay:** browse saved snapshots and load any past state.
7. **Return to Live:** exit replay mode and restore the active session.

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
