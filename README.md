<h1 align="center">Sentinel Spatial</h1>

<p align="center">
  <b>See where something changed, and keep the frame that explains why.</b><br>
  <sub>A spatial operations prototype for warehouses and retail.</sub>
</p>

![The Sentinel Spatial 3D dashboard playing its bundled replay](docs/readme/overview.jpg)

## ▍The demo

![Capture of Sentinel Spatial's dashboard replay running locally](docs/readme/demo.gif)

The recording comes from the actual [integration dashboard](https://github.com/Zakee47/sentinel-spatial/tree/integration/dashboard) running in replay mode. It does not connect to cameras or control a drone. The default branch has the brief, contracts, and site schema; the runnable dashboard is on `integration`.

## ▍The workflow

```mermaid
flowchart LR
    A["Camera or drone observations"] --> B["Shared 3D digital twin"]
    B --> C["Image crop for a small judgement"]
    C --> D["OpenAI Decisions result"]
    D --> E["Devin mission planning"]
```

## ▍Repository map

- Product brief: [docs/BRIEF.md](docs/BRIEF.md)
- Hackathon plan and workstreams: [docs/PLAN.md](docs/PLAN.md)
- Contracts (API, events, WebSocket, replay): [contracts/API.md](contracts/API.md)
- Site config (geometry, thresholds): [config/site.yaml](config/site.yaml) · DB schema: [db/schema.sql](db/schema.sql)

## ▍Run it

```sh
git clone --branch integration https://github.com/Zakee47/sentinel-spatial.git
cd sentinel-spatial/dashboard
npm ci
npm run dev
```

Open `http://localhost:5173/?replay=demo.jsonl` for the key-free, read-only replay. For live services, copy the root `.env.example` to `.env` and follow the component READMEs for `OPENAI_API_KEY` and, for the mission agent, `DEVIN_API_KEY`.
