# Before It Breaks — Change-Impact & Blast-Radius Simulator (INNOVEDAM 2026 | PS-04)

A 100% deterministic, browser-native engineering intelligence prototype built for **INNOVEDAM 2026 (Track PS-04: Before It Breaks)** at Vedam School of Technology, Pune.

## 1. Overview & Problem Scope
Modern enterprise systems rely on interconnected APIs, databases, auth services, and event queues. A single local change can trigger cascading downstream failures. This prototype ingests enterprise topology, dependency, telemetry, and change workbooks (`.xlsx` / `.csv`) to compute exact direct and indirect blast radius, classify uncertainty, safely terminate circular dependencies, and recommend actionable engineering mitigations—without hallucinations or paid APIs.

## 2. Core Logic & Simulation Rules (R1–R6)
The engine implements all six official PS-04 benchmark rules deterministically:
* **R1 (Direction):** Consumers depend on providers; impact propagates strictly `provider_id → consumer_id`.
* **R2 (First-Hop Contract Filter):** `Unavailable` exposes all first-hop contract types (`API`, `Data`, `Event`, `Auth`). `Incompatible` changes expose only matching contract types (with `Schema incompatible` explicitly mapped to `Data`).
* **R3 (Indirect Propagation):** From Hop 2 onward, all downstream contract types are exposed.
* **R4 (Risk & Uncertainty Classification):**
  * `Hard` + (`Confirmed` or `Observed`) → **High**
  * `Soft` + (`Confirmed` or `Observed`) → **Degraded**
  * `Unknown` strength or `Inferred` evidence → **Uncertain**
* **R5 (Path Math & Cycle Safety):** Path risk equals the **weakest link** (`High > Degraded > Uncertain`). When multiple paths exist, the **strongest path wins**. The root component is always **High**, and all graph cycles are detected and safely terminated.
* **R6 (Simulation Boundary):** All outputs represent **simulated risk exposure**, not guaranteed production outage predictions.

## 3. Architecture & Tech Stack
* **Frontend & Engine:** Single-file HTML5 / CSS3 / Vanilla JavaScript (`index.html`) — zero backend latency, works offline.
* **Data Ingestion:** [SheetJS (xlsx)](https://sheetjs.com/) for real-time client-side `.xlsx` and `.csv` parsing.
* **Graph Visualization:** [Cytoscape.js](https://js.cytoscape.org/) for interactive directed breadth-first blast-radius graphs.
* **Telemetry & Shadow Detector:** Cross-checks all 600 telemetry call logs against documented dependencies to surface per-link latency/error evidence and auto-flag any undocumented live calls as **Shadow Dependencies (`Uncertain`)**.

## 4. How to Run
1. Open `index.html` directly in any modern browser (Chrome / Edge / Firefox) or visit the live Vercel deployment.
2. Click **Upload PS04 Excel (.xlsx)** and select `PS04_Before_It_Breaks.xlsx`.
3. Explore **Tab 1 (Live Simulator)** for interactive graphs and mitigations, **Tab 2 (Jury Batch Evaluation)** to upload unseen test files and export benchmark CSVs, and **Tab 3 (Telemetry)** for link health and shadow dependencies.

## 5. Evaluation Evidence (Verified Scenarios)
Tested against all 36 practice changes in `PS04_Before_It_Breaks.xlsx`:
* **High Blast-Radius & Cycle Termination (`CH013` — `S006` Unavailable):** Identifies **22 affected downstream services** (1 High, 15 Degraded, 6 Uncertain) and safely terminates **2 circular cycles** (`S042 ↔ S047`) without infinite recursion.
* **Contract Type Mapping (`CH007` — `S002` Schema incompatible):** Correctly maps `Schema incompatible` to `Data` contracts on the first hop.
* **All Cycle-Hitting Changes Verified:** `CH009`, `CH010`, `CH013`, and `CH036` terminate cleanly with explicit cycle alerts.

## 6. Assumptions & Limitations
* Synthetic competition datasets simplify real-world load balancing, retry storms, and dynamic failover.
* Shadow dependencies inferred from telemetry are conservatively labeled `Uncertain` until confirmed by service owners.

## 7. Author & Disclosure (Solo Entry)
* **Developer:** Prince Labana — End-to-End Architecture, R1–R6 Graph Engine, Telemetry Shadow Detector, UI/UX, Testing & Demo.
* **Third-Party Libraries:** SheetJS (`xlsx@0.18.5`), Cytoscape.js (`cytoscape@3.28.1`).
