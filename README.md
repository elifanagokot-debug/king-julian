# Workshop Kit

Starter kit for the Centrale Marseille workshop.

**Open topic**: each team chooses its own project, approach, tools and interface.

The kit is an optional starting point: a market dataset with a fictional portfolio, a Python API that serves them and a sample dashboard. You can extend it, repurpose it or start from scratch.

## Getting started

In each group, one person creates a fork for the group and invites the other members. Clone this fork and open the folder in Orca. Use Node.js 24, npm and Python 3.9 or higher (`python3` command). The backend uses the Python standard library.

```sh
npm ci
npm run dev
```

Open the local address shown by Vite. **Investment** compares the fictional portfolio with its benchmark by stock, sector and country. **Research** lets you filter the universe and open the FMP profiles. Locally, Vite starts together with the data server and forwards the `/api/workshop.json` request to it.

| Folder | Role |
| --- | --- |
| `frontend/` | Navigation, dashboard, issuer profiles and types for the API JSON |
| `backend/` | Python API, CSV validation, exposure calculations and JSON export |
| `data/research/` | CSV snapshot and data dictionary |

To run only the API, use `npm run dev:backend`, then open `http://127.0.0.1:4178/api/workshop.json`.

## Working as a team

1. Check the fork name with `git remote get-url origin` and your GitHub login with `gh auth status`. If needed, log in with `gh auth login --web --git-protocol https`.
2. Have the first issue created in your fork from Orca using the `github-issues` skill. If the Issues tab is missing, the owner enables it under **Settings → General → Features**.
3. Work on a branch, review the diff, then use the `git-commit` skill. Open the PR against your fork's `main`. Another person reviews and tests the change.
4. If you want to visualize branches in Orca, search for **Git Graph** under **Settings → Plugins**. The two work skills are versioned in the repository. Codex and OpenCode find them under `.agents/skills/`, Claude Code under `.claude/skills/`.

```sh
npm test
npm run build
```

## Team king-julian

| Name | Role |
| --- | --- |
| Elifana Gokot | TBD |
| Nourane Chaouachi | TBD |
| Kevin Mani | TBD |
| Klea Shuli | TBD |

## Data

The [research CSVs](data/research/) are included in the clone. They provide the summary indicators for the 209 issuers and the weights of the 211 benchmark constituents. The [positions.csv](data/research/positions.csv) file contains 12 fictional positions. The portfolio is entirely fictional. The [data dictionary](data/research/README.md) specifies the columns, their units and how missing data is handled. Put exports with restricted usage in `data/local/`, outside the public front end and in line with the source licenses. Keep API keys (models, data providers) in the environment of your server or local script, never in the code.

## Publishing a demo

On your public fork, the owner enables **Actions**, then selects **GitHub Actions** under **Settings → Pages → Build and deployment → Source**. In **Actions → Déployer sur GitHub Pages**, click **Run workflow** on `main`.

The job publishes the `dist/` folder. Its output contains the public link. Subsequent merges into `main` redeploy the front end. GitHub Pages serves static files. During the build, the backend generates `dist/api/workshop.json` with the same structure as the local API. The front end reads this file in the published demo. For the final presentation, run any calls that require a key locally. If you publish a prerecorded scenario, state this in your interface.

## January final presentation

Present your project through a concrete case: the problem you chose, what you built, how to verify an important result and which decision mattered most. For the kickoff session, aim for a first usable user flow and a PR that allows the work to be picked up again.
