<h1 align="center">Sentinel · Spatial AI</h1>

<p align="center">
  <b>See the floor. Find the shelf or rack that needs attention. Plan the next check.</b><br/>
  <sub>A shared 3D site view for warehouse patrols and retail observations.</sub>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-3776ab?style=flat-square&amp;logo=python&amp;logoColor=white"/>
  <img alt="FastAPI" src="https://img.shields.io/badge/API-FastAPI-009688?style=flat-square&amp;logo=fastapi&amp;logoColor=white"/>
  <img alt="PostgreSQL" src="https://img.shields.io/badge/storage-PostgreSQL-4169e1?style=flat-square&amp;logo=postgresql&amp;logoColor=white"/>
  <img alt="Three.js" src="https://img.shields.io/badge/dashboard-Three.js-111827?style=flat-square&amp;logo=threedotjs"/>
  <img alt="OpenAI Decisions" src="https://img.shields.io/badge/OpenAI-Decisions-111827?style=flat-square&amp;logo=openai"/>
</p>

<p align="center">
  <img src="docs/assets/hero.svg" alt="Animated illustration of a warehouse aisle and a signal moving from observations to a shared site twin and operations" width="1040"/><br/>
  <sub>Illustrated event flow, not live footage.</sub>
</p>

<p align="center">
  <a href="#pipeline">Pipeline</a> ·
  <a href="#demo">Demo</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="contracts/API.md">API contracts</a> ·
  <a href="docs/BRIEF.md">Product brief</a>
</p>

---

## The problem

A shelf observation or rack-bay issue is more useful when an operator can see where it happened and what needs checking next. Sentinel brings camera observations and drone patrol events into a common 3D site frame. Its design uses OpenAI Decisions for small judgments on image crops and a Devin mission agent for patrol requests and staff tasks. The default branch contains the contracts, site configuration, database schema and Decisions stubs; the runnable dashboard is in the integration snapshot below.

## Pipeline

```mermaid
flowchart LR
    C["Camera observations"] --> E["Site events"]
    D["Drone bay inspections"] --> E
    C --> J["Crop judgments"]
    D --> J
    J --> E
    E --> T["3D dashboard<br/>live or JSONL replay"]
    E --> O["Mission agent<br/>patrol requests and staff tasks"]
```

| Stage | What it does | Open the repo |
| --- | --- | --- |
| **Observe** | Describe shelves, rack bays and observations in the same metric site frame. | [Site configuration](config/site.yaml) · [Event contract](contracts/API.md#event-json--mirrors-dbschemasql-events) |
| **Judge** | Define questions for shelf interactions and bay issues. The default-branch package returns deterministic mock answers. | [Decisions package](decisions/sentinel_decisions/__init__.py) |
| **Record and view** | Store events in PostgreSQL and show them in the Three.js dashboard from the WebSocket stream or JSONL replay. | [Database schema](db/schema.sql) · [Dashboard guide (integration)](https://github.com/Zakee47/sentinel-spatial/blob/324da996acb53654a93dd78869b71e24ca43d5a9/dashboard/README.md) |
| **Follow up** | Request patrols and create staff tasks. The mission agent does not send flight commands. | [Mission agent contract](contracts/API.md#devin-mission-agent-agentsentinel_agent) · [Workstream plan](docs/PLAN.md) |

## Demo

<p align="center">
  <img src="docs/assets/dashboard-replay.jpg" alt="Sentinel's read-only dashboard replay showing the 3D warehouse twin, simulated drone, and timeline controls" width="1040"/><br/>
  <sub>Actual dashboard screenshot from a local JSONL replay of simulator events. Not a live camera feed or a hardware flight.</sub>
</p>

## Quick start

### Run the dashboard replay

From a clone of this repository, use the pinned integration snapshot with Node.js 22. Replay does not need a backend, database, API keys or drone.

```bash
git fetch origin
git switch --detach 324da996acb53654a93dd78869b71e24ca43d5a9
cd dashboard
npm ci
npm run dev
```

Open [localhost:5173/?replay=demo.jsonl](http://localhost:5173/?replay=demo.jsonl). To verify the dashboard from the same directory:

```bash
npm run lint && npm run typecheck && npm test
npm run build
```

### Smoke-test the Decisions stubs on the default branch

From the repository root on `main`, with Python 3.11 or newer:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e decisions
python -c 'from sentinel_decisions import bay_issue; print(bay_issue(b"").to_event_decision())'
```

This prints a mock `bay_issue` event decision with value `ok`; it does not contact OpenAI.
