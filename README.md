# Ylläri-Zombit

[![web](https://github.com/Gerlitek/zombiet-peli/actions/workflows/web.yml/badge.svg)](https://github.com/Gerlitek/zombiet-peli/actions/workflows/web.yml)
[![api](https://github.com/Gerlitek/zombiet-peli/actions/workflows/api.yml/badge.svg)](https://github.com/Gerlitek/zombiet-peli/actions/workflows/api.yml)
[![infra](https://github.com/Gerlitek/zombiet-peli/actions/workflows/infra.yml/badge.svg)](https://github.com/Gerlitek/zombiet-peli/actions/workflows/infra.yml)

> **Suomeksi:** Selainpeli, jonka idea, tarina ja hahmot ovat lapsen suunnittelemia. Taustalla on serverless-Azure, jonka koko infrastruktuuri on koodina: Bicep, Azure Policy, GitHub Actions ja OIDC. API pysäyttää itsensä, kun vuorokausikatto ylittyy. [Pelaa](https://zombit.gerlitek.fi) tai [lue pelistä](https://zombit.gerlitek.fi/tietoa/).

A browser game on a serverless Azure stack, built, governed and deployed entirely as code. Live at **[zombit.gerlitek.fi](https://zombit.gerlitek.fi)** (desktop).

*Ylläri-Zombit* ("Surprise Zombies") is written in TypeScript and Phaser 4. The idea, story and characters were designed by a child. The game and its website are in Finnish, made for a Finnish audience.

## What it covers

| Area | Implementation |
|---|---|
| Infrastructure as code | Every Azure resource in Bicep, on two levels: subscription guardrails and bootstrap deployed by the owner, the application deployed by CI into one resource group. Azure Developer CLI for local provisioning |
| CI/CD | GitHub Actions with OIDC federation bound to the `production` environment, no stored secrets. `what-if` before every infra deploy, manual approval before every deploy |
| Identity and access | Managed identities only, no storage account keys, basic publishing auth disabled. CI is Contributor on the resource group only. The API's identity has a custom role that can stop the app and nothing else |
| Governance | Azure Policy on the subscription: only planned resource types, and only in their cheapest settings (Flex Consumption, one instance, 512 MB, LRS, capped logs). Neither CI nor a mistake can create anything else |
| Cost control | Budget alerts and a cost anomaly alert. Daily caps on writes and requests: over a cap the API stops itself through the management API, independent of delayed cost data. Tested in production |
| Serverless API | Azure Functions (Python) on Flex Consumption, Table Storage for scores and counters, validation and request size limits, CORS limited to the game's domain |
| Data layers | Raw events as JSON in Blob Storage (deleted after 30 days by a lifecycle rule), nightly job to curated Parquet and the summary on the [stats page](https://zombit.gerlitek.fi/tilastot/) |
| Monitoring | Application Insights and Log Analytics with a daily cap and sampling |
| Privacy | Only a nickname and a random session id. No IP addresses or third-party analytics |
| Testing | pytest and ruff for the API, Vitest and type check for the game, all in CI |
| Front end | TypeScript, Vite, Phaser 4, Chart.js. Static hosting outside Azure, deployed over SSH |

## Architecture

```mermaid
flowchart LR
    GH["GitHub Actions"]
    subgraph Web["WEB HOST"]
        Game["Browser game"]
        Dash["Stats page"]
    end
    subgraph Azure["AZURE, ALL IN BICEP"]
        API["Functions API"] --> Scores[("Score table")]
        API --> Raw[("Raw JSON")]
        Raw -->|"nightly cleanup"| Cur[("Curated Parquet")]
    end
    GH -->|"SSH"| Game
    GH -->|"OIDC"| API
    Game --> API
    Dash -->|"GET /api/stats"| API
    %% Invisible spacer: keeps the right edge free for GitHub's zoom buttons
    Cur ~~~ Space["Curated Parquet"]
    classDef hidden fill:none,stroke:none,color:transparent
    class Space hidden
```

The game sends scores and events to the API. The stats page reads the summary made by the nightly job from `GET /api/stats`. The reasoning behind each choice is in [docs/architecture.md](docs/architecture.md).

## Documents

- [docs/architecture.md](docs/architecture.md): architecture, cost limits and decisions
- [docs/game-design.md](docs/game-design.md): game design
- [CHANGELOG.md](CHANGELOG.md): release history
- [Visual concept](https://zombit.gerlitek.fi/konsepti/) (in Finnish): characters and look, with animations (source `web/public/konsepti/`)
- [About the game](https://zombit.gerlitek.fi/tietoa/) (in Finnish): how the game came to be and what it does, with screenshots (source `web/public/tietoa/`)

## Repository layout

| Folder | Contents |
|---|---|
| `web/` | Game, stats page and about page: Vite, TypeScript, Phaser 4, Chart.js |
| `api/` | API: Azure Functions (Python), score table, telemetry and the nightly curated job |
| `infra/` | Azure resources in Bicep |
| `azure.yaml` | azd: provisioning and deployment of the Azure side |
| `.github/workflows/` | CI/CD: infra, api and web |
| `docs/` | Documents |

## Development

```
cd web
npm install
npm run dev     # game at http://localhost:5173
npm test        # unit tests (Vitest)
npm run build   # type check and production build into dist/
```

Stats page with made-up numbers in development mode: http://localhost:5173/tilastot/?demo

API (Python 3.12), the same commands as in CI:

```
cd api
pip install -r requirements.txt pytest ruff
ruff check .
pytest -q
```
