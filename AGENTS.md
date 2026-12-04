# AGENTS.md — RHS AI Solutions Swarm Mode Operating Contract (`trailblazer-arcade-hq`)

This repository is governed by **RHS AI Solutions Swarm Mode**. All AI agents, subagent workers, and automated contributors MUST follow this contract before modifying any file.

---

## 1. Repository Classification & Metadata

- **Manifest:** [`swarm.config.json`](./swarm.config.json)
- **Repository:** `Rhsjp1/trailblazer-arcade-hq`
- **Tier:** **Tier 3 — Static HTML5 / CSS3 / Vanilla JS / PWA**
- **Stack:** `html5`, `css3`, `vanilla-js`, `pwa`
- **Primary Host:** `github-pages`
- **Enabled Pillars:**
  - **Pillar 1 (`agentWorkflow`):** `true` — Multi-agent Fan-Out / Fan-In orchestration via `swarm.config.json` and `AGENTS.md`.
  - **Pillar 2 (`inAppSwarm`):** `false` — Pure client-side static PWA with no server API or LLM orchestration runtime. Do **not** add `/api/**`, server proxies, or `SWARM_MODE_ENABLED` runtime scaffolding unless the project is explicitly promoted to Tier 1/2.
  - **Pillar 3 (`dockerSwarm`):** `false` — Hosted statically on GitHub Pages. Do **not** add `Dockerfile`, `docker-stack.swarm.yml`, or `deploy/swarm/` assets unless self-hosting is explicitly approved.
- **Branch Policy:** Never commit or push directly to `main` or `master`. Work on feature branches (`feat/swarm-<topic>` or `fix/<topic>`) and open a Pull Request against `main`.

---

## 2. Tier 3 Non-Breaking GitHub Pages Rules

`trailblazer-arcade-hq` must continue running directly from GitHub Pages static file hosting (including project subpath URLs such as `https://<owner>.github.io/trailblazer-arcade-hq/`) and offline PWA installs with **zero build step**:

1. **Zero-Build Browser Execution:** All application code must execute natively in modern browsers using standard HTML5, CSS3, and Vanilla ES2020+ JavaScript. Do **not** introduce Node/npm build steps, JSX/TypeScript compilation requirements, or bundler outputs (`dist/`, `node_modules/`) as runtime prerequisites.
2. **Subpath-Safe Relative URLs:** All asset links, script imports, manifest fields (`start_url: "./"`, `scope: "./"`), and service worker registrations must use relative (`./...`) paths—never root-absolute `/...` paths that break under GitHub Pages project subpaths.
3. **Offline-First & Zero Third-Party Runtime Dependencies:** Do not add external CDN scripts, external font fetches, analytics beacons, or remote API calls that violate offline PWA reliability or child-safe privacy expectations. Keep inline SVG assets, Web Audio synthesis, Web Speech API fallbacks, and dynamic/relative PWA manifest support intact.
4. **Entry-Point Parity:** `index.html` is the live GitHub Pages entry point and `trailblazer-arcade-hq.html` is the portable standalone distribution shell. Changes integrated into the UI/engine shell must preserve both files in working parity during Fan-In.
5. **No Committed Secrets:** Never commit `.env*`, tokens, credentials, or server configuration files.

---

## 3. Fan-Out / Fan-In Non-Overlapping File Ownership

Parallel work MUST follow a strict **Fan-Out / Fan-In** protocol using the non-overlapping `ownedPaths` defined in [`swarm.config.json`](./swarm.config.json):

| Role | Write Access | `ownedPaths` (Exclusive) | `readOnlyPaths` |
| :--- | :--- | :--- | :--- |
| `orchestrator` | No (`false`) | `[]` | Entire repo (coordinates Fan-Out/Fan-In & final PR gate) |
| `curriculum-worker` | Yes | `data/**`, `curriculum/**`, `js/curriculum/**`, `assets/curriculum/**` | `index.html`, `trailblazer-arcade-hq.html`, `styles/**`, `js/engine/**`, `js/ui/**`, `tests/**`, `scripts/**`, `swarm.config.json`, `AGENTS.md` |
| `ui-engine-worker` | Yes | `index.html`, `trailblazer-arcade-hq.html`, `styles/**`, `js/engine/**`, `js/ui/**`, `assets/icons/**`, `manifest.json`, `manifest.webmanifest`, `sw.js` | `data/**`, `curriculum/**`, `js/curriculum/**`, `assets/curriculum/**`, `tests/**`, `scripts/**`, `swarm.config.json`, `AGENTS.md` |
| `governance-worker` | Yes | `swarm.config.json`, `AGENTS.md`, `README.md`, `.github/**` | `index.html`, `trailblazer-arcade-hq.html`, `data/**`, `curriculum/**`, `js/**`, `styles/**`, `assets/**`, `tests/**`, `scripts/**` |
| `verifier` | Yes (tests/scripts only) | `tests/**`, `scripts/**` | `index.html`, `trailblazer-arcade-hq.html`, `data/**`, `curriculum/**`, `js/**`, `styles/**`, `assets/**`, `manifest.json`, `manifest.webmanifest`, `sw.js`, `swarm.config.json`, `AGENTS.md`, `README.md`, `.github/**` |

### Parallel Execution Protocol
1. **Contract-First Before Fan-Out:** Before launching `curriculum-worker` and `ui-engine-worker` in parallel, lock down shared data contracts—specifically:
   - The **30-game catalog schema** where each game entry has a unique identifier (`id`) and a `variations` array of exactly **4 variations** (`120` total playable variations).
   - Shared state keys (`STORAGE_KEY`, `bestScores`, `itemMastery`, `curriculum` categories) consumed by both UI views and curriculum loaders.
2. **Strict Path Isolation:** Workers MUST NEVER edit files outside their `ownedPaths`. Cross-track dependencies are passed through agreed interfaces or integrated cleanly during the **Fan-In** step.
3. **Single Verifier Pass on Fan-In:** Once all parallel tracks converge, run one unified verification pass executing every command in `swarm.config.json -> gates` plus a full `git diff` audit before committing or opening a PR.

---

## 4. `localStorage`, IndexedDB & Passport Sync Compatibility Guarantees

Existing learners store progress locally on-device and transfer profiles across devices via **1-Tap Trailblazer Passport Sync (`TB1-...`)** and JSON backups. All code changes MUST preserve 100% backward compatibility with existing persisted learner profiles:

1. **Primary Persistence Key (`localStorage`):**
   - `STORAGE_KEY = 'trailblazer_arcade_hq_v2'` MUST NOT be renamed, wiped, or invalidated.
   - `loadState()` MUST continue deep-merging parsed JSON onto `createInitialState()` defaults so existing player fields (`callsign`, `motto`, `xp`, `coins`, `streak`, `lastStreakDate`, `lastMood`, `theme`, `soundEnabled`, `gradeLevel`, `avatar`, `ownedGear`, `skillPoints`, `categoryMastery`, `itemMastery`, `bestScores`, `mission`, `unlockedBadges`, `recentWins`, `curriculum`) hydrate cleanly without data loss.
   - Expanding the arcade from 4 games to **30 games x 4 variations** MUST extend `bestScores` (or add an additive map such as `variationMastery` / `gameProgress`) **additively**, preserving existing legacy `bestScores` keys (`bounce`, `match`, `race`, `story`) and defaulting any newly added game keys when loading older saved state.
2. **Voice Studio Storage (`localStorage` + IndexedDB):**
   - `VOICE_META_KEY = 'trailblazer_voice_meta_v1'` and IndexedDB database `'trailblazer_voice_db'` (object store `'clips'`, `keyPath: 'id'`) MUST remain compatible and continue failing gracefully when IndexedDB or `localStorage` quota is restricted.
3. **1-Tap Cross-Device Passport Sync (`TB1-...`) & Magic Sync Links:**
   - `encodePassportCode()` outputs `'TB1-' + btoa(unescape(encodeURIComponent(JSON.stringify({ v: 1, exportedAt, state, voiceMeta }))))`.
   - `decodePassportCode(rawInput)` MUST continue accepting both raw `TB1-...` tokens and full URLs containing `?passport=TB1-...` (auto-detected on load via `URLSearchParams(window.location.search)`), validating `typeof incomingState.xp === 'number'`, and applying state through `applyImportedStateObj(incomingState, voiceMeta)` with deep-merge defaults.
   - Any older `v: 1` `TB1-...` Passport code or `trailblazer-passport-*.json` backup exported prior to the 30-game expansion MUST still import cleanly into newer builds without throwing validation errors or discarding XP, Coins, Gear, Badges, Leitner `itemMastery`, or custom parent `curriculum`.

---

## 5. Verification Commands

Run all verification gates from the repository root (`/home/antigravity/trailblazer-arcade-hq-repo` or CI runner root) after every Fan-In and before opening a Pull Request:

### 1. Validate `swarm.config.json` JSON Syntax
```bash
python3 -m json.tool swarm.config.json > /dev/null
```

### 2. Gate: `syntax` (Extract Inline `<script>` & Run `node --check`)
Runs the `gates.syntax` command from `swarm.config.json`, extracting inline JavaScript `<script>` blocks from `index.html` (and `trailblazer-arcade-hq.html` if present) into temporary files for `node --check`, plus checking any `.js`/`.mjs` modules in `data/`, `curriculum/`, `js/`, `scripts/`, `tests/`, and `sw.js`:
```bash
node -e 'const fs=require("fs"),cp=require("child_process");const cfg=JSON.parse(fs.readFileSync("swarm.config.json","utf8"));cp.execSync(cfg.gates.syntax,{stdio:"inherit"});'
```

### 3. Gate: `catalog-check` (Confirm 30 Games x 4 Variations Each)
Runs the `gates["catalog-check"]` command from `swarm.config.json`, verifying that the game catalog defines exactly **30 games** with unique identifiers and **4 variations each** (`120` variations total):
```bash
node -e 'const fs=require("fs"),cp=require("child_process");const cfg=JSON.parse(fs.readFileSync("swarm.config.json","utf8"));cp.execSync(cfg.gates["catalog-check"],{stdio:"inherit"});'
```

### 4. Inspect Diff & Ownership Compliance Before PR
```bash
git status -s
git diff --stat
```
Confirm no secrets, no unintended file modifications outside track `ownedPaths`, and no broken relative paths for GitHub Pages.

---

## 6. Human Approval Gates

Stop and request explicit human approval before performing any of the following actions:
- Publishing or modifying live GitHub Pages deployment settings, branch source, or custom domains (`production-deploy`, `github-pages-config-change`)
- Making breaking schema changes to `trailblazer_arcade_hq_v2`, `trailblazer_voice_meta_v1`, `trailblazer_voice_db`, or the `TB1-` Passport format (`storage-schema-breaking-change`, `passport-format-breaking-change`)
- Merging or force-pushing to protected branches (`main`, `master`) or exposing public sharing endpoints (`public-sharing`)
