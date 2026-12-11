# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project uses a versioning scheme inspired by [Semantic Versioning](https://semver.org/).

> **On version numbers:** this file was written retroactively from `git log`, since the
> project didn't keep a changelog before. In the process, the historical version numbers
> were corrected: the kit only ever had one major line, but two releases were mislabeled
> as major bumps (`2.0`, then `3.0` in the public `harness-kit-install` repo for the very
> same sync point the private repo still called `2.0`). They are renumbered below as
> `1.2.0` and `1.3.0`. `1.1.0` never existed and is intentionally skipped. `4.0` (briefly
> used for the dual-graph release) was already self-corrected to `1.4.0` before this file
> existed, so it needed no change. Going forward, bump this file — in both repos, kept in
> sync — instead of only the `Version:` line in the README.
>
> **Short labels = kit versions.** Filenames and docs also use the short labels
> **v1/v2/v3/v4** (e.g. `prompts/07_upgrade_v3_to_v4.md`). They predate the `1.x`
> numbering but are the same lines of work, so they map one-to-one:
>
> | Label | Kit version | What it is |
> |---|---|---|
> | v1 | 1.0 | Initial release (agents, async logs, `git-reviewer`) — there is no 1.1 |
> | v2 | 1.2 | Lean workspace architecture |
> | v3 | 1.3 | graphify + contextual memory |
> | v4 | 1.4 | Dual knowledge graph |
>
> So a "v3→v4 upgrade" is a "1.3→1.4 upgrade". Filenames keep the short label so that
> existing links and already-installed projects keep working.

## [1.10.1] - 2026-12-11

### Fixed
- The `Search` line of the `AGENTS.md` handshake no longer renders nested backticks (``MCP `codebase-memory` ``) for the `codebase-memory` and `codegraph` engines.

## [1.10.0] - 2026-12-10

### Added
- Optional piece for the shared vault: `harness-boveda.cjs` with hooks for Claude Code, Codex, Antigravity and OpenCode (record when tasks are opened or closed; `--instalar` registers them) and the manual `/anotar-boveda` skill, which does not duplicate entries. Without `HARNESS_VAULT` it does nothing.

## [1.9.0] - 2026-12-10

### Added
- `prompts/08_upgrade_1x_to_18.md`: migration playbook for projects on kit 1.5/1.6 (per-version feature matrix, apply/propose/never-touch table, order of steps, verification and the `Kit-Version` seal asked at the end). Update mode gains step **S6** (agent matrix diff + Antigravity linking) and now points to the playbook.
- `harness-merge-instructions` lists the text that `--adopt` removes (also under `--dry-run`), and `01_init.md` says where each kind of project-owned content should move before adopting.
- README: optional recommendation of a Markdown folder shared between agents for milestone notes. The kit does not depend on it.

### Changed
- Added the Apache 2.0 license with `NOTICE` and `TRADEMARKS.md` files.
- README redesigned (English and Spanish), with a sample of the harness in action under `samples/`.

## [1.8.0] - 2026-12-03

### Added
- Google Antigravity (`agy`) agent in `harness-agents.json`: skills in `.agents/skills/`, path rules in `.agents/rules/` (`trigger: glob` + `globs`, converted from `.harness/path-rules/` via `rulesFormat: antigravity-glob`) and the env guard in `.agents/hooks.json` (`agy-hooks-json`).
- Antigravity `SessionStart` hook (`node ../init.cjs --agy-hook`, single-line JSON `injectSteps` on stdout) and optional `--deny-cmd=npm,yarn` in `harness-guard-env.cjs` / `harness-link-hooks.cjs` (parity with `permissions.deny`). No `.agents/settings.json`/permissions are ever written: Antigravity ignores them by design.
- `init.cjs` accepts the code-engine MCP entry in `.agents/mcp_config.json` as well as `.mcp.json`; `01_init` writes both when Antigravity is detected.
- `harness-guard-env.cjs` answers Antigravity payloads (`toolCall`) with exit 0 and `{"decision":"deny"|"allow"}` on stdout; Claude Code/Qwen/OpenCode keep exit 2.

### Changed
- `gemini-cli` is now legacy and detected only by `.gemini/` (no longer by `GEMINI.md`).
- `.agents/` is no longer treated as obsolete: it is Antigravity's native project root. `--migrar-agents` keeps copying only missing skills.
- `--budget` classifies rules with `trigger: glob|model_decision|manual` as conditional.

### Unverified
- Antigravity docs do not state the hook working directory; `node ../scripts/harness-guard-env.cjs` assumes `.agents/`.

## [1.7.0] - 2026-12-02

### Added
- Path-scoped rules (`PLAN_V14_RULES_POR_CONTEXTO.md`): canonical source `.harness/path-rules/<topic>.md` (frontmatter `paths` required), `scripts/harness-link-rules.cjs` (copies to `.claude/rules/` for agents with the new `rules` capability in `harness-agents.json`, rejects files without `paths`, warns about globs with no match, writes `INDEX.md` and a `# harness-kit:rules` `.gitignore` block, `--check`/`--dry-run`/`--list`), templates in `templates/path-rules/` and a new `01_init.md` §6b with the classification table and the load test. `AGENTS.md` gets one trigger row pointing to `INDEX.md`.
- `init.cjs --budget` counts `.claude/rules/` files without `paths` (always loaded) and lists the conditional ones apart.
- Update mode now diagnoses and proposes (never rewrites project prose): movable restrictions, unadapted rules, `git push` in the reviewer, matcher/permissions.
- Guide: load test (§5.4b) and hooks & permissions (§12).
- Optional install-time rules (asked, never default; `01_init.md` §11b): `templates/optional/skills/desplegar/SKILL.md` (user-only deploy skill with `disable-model-invocation: true`, no push) and `templates/optional/git-hooks/commit-msg` (rejects AI co-authorship/attribution, allows human co-authors; activated with `core.hooksPath` after confirmation).

### Changed
- `CLAUDE.md.template`: `{{PROJECT_SPECIFIC_RESTRICTIONS}}` → `{{UNIVERSAL_RESTRICTIONS}}` (max. 5, universal only) plus a pointer to path rules; domain notes point to `.harness/context/`.
- **Permissions (behavior change for new projects):** `settings.json.template` no longer auto-approves `git add *`, `git commit -m *`, `node init.js*` or `node scripts/*` (now `node scripts/harness-*`); the `.env` guard matcher includes `PowerShell`. `harness-link-hooks` updates the matcher that an earlier kit version installed and keeps a customized one.
- `rules-library/` files are no longer copied as is: `01_init.md` §6 asks to replace the «copy and adapt» header and check against the real stack.

### Fixed
- `agent-git-reviewer` rule no longer orders `git push`; publishing is the user's decision.
- `doc-code-audit` template: `allowed-tools` now lists the code-engine tools (`Bash(codegraph *)`, `mcp__codegraph__codegraph_explore` and the `codebase-memory-mcp` ones); with `context: fork` the subagent could not call them before. Found while migrating atalaya-defi.
- `codegraph` maintenance block: `codegraph sync -q .` is now the primary command; `scripts/index-code.*` are mentioned only if the project installed them.

## [1.6.0] - 2026-12-01

### Changed (skills)
- Skills in `templates/skills/` now use the `folder/SKILL.md` layout with frontmatter (`name`, `description`, `allowed-tools`; `doc-code-audit` also gets `context: fork` and `argument-hint`), per `docs/guia-crear-config-claude-code.md`. `load-memory.md` / `update-memory.md` became `load-memory/SKILL.md` / `update-memory/SKILL.md`.

Proposals with tasks, and parallel workspaces as an allowed exception. The file layout stays
compatible with already installed projects, but the scripts are stricter (see *Changed*): a
task must be a line `- [ ] ID: text` and is matched by its ID, with no partial matching.

### Added
- **Credentials guard for every agent:** `scripts/harness-guard-env.cjs` blocks reading or editing `.env`, `.env.<any environment>` and `*.env` (allows `.env.example`) and also checks Bash commands; it only inspects paths and commands, never written content. `scripts/harness-link-hooks.cjs` registers it as a `PreToolUse`/`BeforeTool` hook in Claude Code, Gemini CLI and Qwen Code, as a plugin in OpenCode, and prints the manual step for Codex and Kimi Code (`guard` field in `harness-agents.json`). It is a guard against accidents, not a security boundary. `settings.json.template` also adds a minimal `permissions.deny`.
- **`harness-link-skills.cjs --migrar-agents`:** copies whatever is missing from the legacy `.agents/skills/` into `.harness/skills/`, never overwriting or deleting; conflicts and symlinks are listed.
- **Update mode, step S2b:** moves the `.claude/settings.json` hook and permissions from `init.js` to `init.cjs` and registers the credentials guard.
- **Proposals:** a proposal is the usual plan (`.harness/plans/plan-<slug>.md`) plus a status
  header (ID, borrador → aprobada → en curso → cerrada | descartada) and a `## Tareas`
  checklist. New template `templates/plans/plan.md.template`, installed as
  `.harness/plans/_plantilla.md` (plans live inside `.harness/`, not in `docs/`). No new file types and no new scripts: the 2026-09-08
  decision against OpenSpec-style ceremony stands.
- **`STATE.md` grouped by proposal:** `### <ID> — <name> · <status> · [plan](…)` sections,
  `▶` for the active one, a `### Sueltas` section, and marks `[ ]` `[~]` `[x]` `[-]`.
- **Parallel workspaces:** `harness-start.js --paralelo` (max 3). Without it, the script
  refuses to open a second workspace. `orden.md` gains a "Ficheros / áreas que toca" field
  (mandatory in parallel) and the script shows the areas declared by the other workspaces.
- **"En curso" in `activeContext.md`:** one line per open workspace; start adds its own,
  finish removes only its own, so several windows don't overwrite each other.
- `harness-finish.js` warns when the last task of a proposal is done.
- **Coherence check in `init.js`:** `node init.js` now fails when a `[~]` task has no workspace
  folder (or a workspace folder has no `[~]` line) or when a task ID is repeated with a mark or
  workspace, and warns about repeated IDs without a mark and about broken `[plan](…)` links.
  It lives in the shared module `scripts/harness-lib.cjs`, loaded by a small stub in `init.js`.
- **Update mode in `prompts/01_init.md`:** when the project already has a harness skeleton, the
  installer decides the mode by which files exist, takes a backup first
  (`.harness/backups/<date>/` with a manifest, git-ignored, plus the git branch
  `harness/actualizar-esqueleto`) and then adjusts only the structure: kit files, the `init.js`
  stub, and workspace marks (steps S1–S5). If there is nothing to adjust it says so and stops.
- **The kit is used from a local clone outside the project** and is no longer copied into it:
  prompts refer to it as `{KIT}`. What the installed scripts need later is installed inside the
  harness: `scripts/harness-lib.cjs` and `.harness/kit-templates/` (the templates read by
  `harness-merge-instructions --sync`, which also looks there as its last candidate).
- `tests/estructura/run.js`: structure tests on synthetic repos (not installed in projects).
- **Search-tool guides** in `docs/busqueda/`: one guide per optional tool (`codegraph`,
  `codebase-memory`, `qmd`: what it is, when to use it, install, configure, index, use, uninstall,
  limits) plus `INDEX.md` saying which tool fits code or documents. The `qmd` commands are marked
  as not verified against its README.
- **Context budget check (`node init.cjs --budget`):** `scripts/harness-lib.cjs`
  (`medirPresupuestoContexto`) measures each session entry point (`AGENTS.md`, `CLAUDE.md`,
  `GEMINI.md` and instruction files in `scripts/harness-agents.json`), resolving 1-level
  `@path.md` imports confined to the repository without double-counting `AGENTS.md`. Ordinary
  `node init.cjs` runs emit `0` lines at or below `2,500` estimated tokens and a single `ℹ️`
  line above that threshold (never failing `[HARNESS OK]`); `node init.cjs --budget` (and
  `harness-merge-instructions.cjs --sync`) prints the `##` section breakdown sorted by weight.
- **Safe orphan-block pruning in `harness-merge-instructions.cjs --sync`:** managed
  `<!-- harness-kit:ID -->` blocks removed from kit templates (`start-here`, `repo-map`,
  `workflow`, `handoff`, `startup`) are retired automatically when their hash matches
  `.harness/instructions.lock.json` (or with `--force`), and preserved with a warning when
  edited by hand.

### Changed
- Tasks are matched by exact ID (`- [ ] ABC-T1:`) instead of a fuzzy substring.
- A pending task is just a line: only `harness-start.js` creates its folder.
- A BLOCKED task goes back to `[ ]` instead of staying unmarked.
- `plans-index.md` becomes the index of proposals (open, ideas, recently closed).
- Rules in `AGENTS.md`, `AGENTS_REFERENCE.md`, `CLAUDE.md`, the orchestrator template and
  the `load-memory` / `update-memory` skills describe the proposal → tasks → workspace cycle.
- `harness-start.js` and `harness-finish.js` now fail where they used to continue silently:
  `start` refuses a task that is missing, done, discarded or repeated; `finish` refuses an
  unfilled Final Report (`Status` must be `COMPLETADO` or `BLOQUEADO`, `Resumen` is required).
- Partial name matching is gone: a task is found by its ID only (compared without case, with
  `.` and other special characters treated like `_`), so a line without `ID:` can no longer be
  opened by its description. The workspace folder uses the ID of the line.
- `COMPLETADO` on a `[-]` line and `BLOCKED` on a `[x]`/`[-]` line no longer change the mark.
- Both scripts load the shared module `scripts/harness-lib.cjs` and stop with "reinstala el
  esqueleto" if it is missing.
- The `ABC` example in `STATE.md.template` is now inside a code block (it no longer counts as a
  task or a plan link), and the manual proposal-closing steps live in one place
  (`docs/AGENTS_REFERENCE.md`).
- The code engine is **optional** in every profile: the installer asks once (default: no) and
  `grep`/`Glob`/`Read` are the base. `none` is the default engine when `PROFILE.md` does not
  declare one (`init.js`, `init.sh`, `code-graph/engines.json`), and its routing tells the agent
  to use `grep`. The engine's `.mcp.json` and `index-code` scripts are installed only if you
  choose an engine.
- The specialist's final report must include `Resumen` (`Status` is a single word, `Commit` is
  optional).
- `INSTALL.md`, `QUICKSTART*.md` and `README*.md` describe cloning the kit outside the project
  instead of copying it in.
- **Minimal always-loaded core and just-in-time guidance:** `AGENTS.md.template` now keeps only
  operating mode, minimal handshake (`.harness/context/activeContext.md` by default; `progress.md`
  and `plans-index.md` on demand), condensed engine routing, non-negotiable rules and a trigger
  table pointing to `docs/AGENTS_REFERENCE.md` (which gains `§7` repository map and knowledge
  search). `CLAUDE.md.template` drops the `startup` block, default `Estructura del proyecto` tree,
  skill rows and duplicated restrictions. Operational steps are delivered just-in-time by
  `harness-start.js`, `orden.md`, `session.md` and `harness-finish.js` (`≤ 15` stdout lines).
- **`node init.cjs` runs only at new-session startup:** `templates/.claude/settings.json.template`
  replaces the `PostToolUse` (`Edit|Write`) and `Stop` hooks with `SessionStart` (`matcher:
  "startup"`), and close/hand-off flows (`harness-finish.cjs`, `prompts/04_phase_handoff.md`,
  `docs/AGENTS_REFERENCE.md` `§4` and agent templates) no longer re-run `node init.cjs` before
  commits, leaving pre-commit verification to the project's real test/build commands.
- **Universal `.cjs` entrypoints & copy-only skill distribution:** all Node.js templates now
  install as `.cjs` (`init.cjs`, `scripts/harness-*.cjs`), eliminating `"type": "module"` ESM
  runtime crashes and conditional installer forks while keeping backwards compatibility for
  existing `.js` skeletons. `.harness/skills/` is now the sole Git-tracked canonical skill folder;
  `harness-link-skills.cjs` copies skills into each detected agent folder (`.claude/skills/`,
  `.gemini/skills/`, etc.) without symlinks or NTFS junctions and manages a `# harness-kit:skills`
  block in `.gitignore` so agent copies stay untracked without hiding custom project skills.

### Removed
- `templates/docs/KNOWLEDGE_GRAPHS.md.template` is no longer installed in projects; its content
  moved to the guides in `docs/busqueda/`. An existing `docs/KNOWLEDGE_GRAPHS.md` is reported by
  update mode and never deleted without confirmation.
- `.agents/` (`agents-standard` in `templates/harness-agents.json`) is no longer created by the kit.

### Fixed
- `harness-finish.js` no longer marks a task done, or logs template text as the summary, when
  the Final Report was left unfilled; it validates everything before writing any file.
- Task IDs containing dots (`upgrade-1.4.2`) are found, so `start` marks `[~]` and `finish`
  marks `[x]`.
- `start` no longer opens a workspace without a matching line in `STATE.md`.
- `STATE.md` grouped by phases (a `###` section without a plan link) is no longer treated as a
  proposal by `start` or `finish`.
- Both scripts preserve CRLF line endings in `STATE.md` and `activeContext.md`.
- `harness-finish.js` no longer drags bullets from the sections after "Resumen de última
  sesión" into that section.
- The plan link in `orden.md` is relative to the workspace folder.
- `session.md` generated by `harness-start.cjs` (and `templates/SESSION.md.template`) no longer
  tells the Specialist to run `harness-finish.cjs`; it embeds the isolated Specialist sequence
  (`node init.cjs`, `orden.md`, `Reporte Final`, commit and notify the Orchestrator).
- `init.cjs` and `init.sh` fall back to `package.json#name` or folder name when `{{PROJECT_NAME}}`
  was left unrendered, validate `.mcp.json` whenever `Motor de código` is not `none` (including
  `MIXTO`), and `AGENTS_REFERENCE.md.template` drops the unrendered `{{DATE}}` header.

## [1.5.0] - 2026-11-13

Retirement of the knowledge-graph layer: knowledge is consulted without an index.
Projects already installed are not touched automatically: the artifacts of the previous
knowledge graph (its output folder, ignore file, query/rebuild scripts and skill) keep
working as they are and can be removed by hand if desired.

### Changed
- Knowledge (`.harness/`, `docs/`, `plan/`) is consulted through `.harness/context/index.md`,
  the OKF brain (optional, via the companion project `harness-okf`) and Grep/Read.
- The DOC / MIXTO / CODE profiles are defined only by the code engine: DOC (0–20 files)
  has no engine and the code is read directly; MIXTO (21–100) makes it optional; CODE
  (>100) makes it mandatory.
- Python is no longer required.
- `Kit-Version` stamp bumped to `1.5.0`; version banners updated in `README.md`,
  `README_ES.md` and `INSTALL.md`.

### Removed
- The kit's knowledge-graph layer: its skill, the query and rebuild scripts, the templates
  and the per-stack exclusion library, its install/usage guide, the check in
  `init.js`/`init.sh` and the automatic rebuild in `harness-finish.js`.

## [1.4.2] - 2026-10-15

Multi-agent skill linking and marker-based instruction merging.

### Added
- `templates/harness-agents.json`: agent matrix (detection paths, native skills folder,
  instruction file) for Claude Code, Gemini CLI, OpenCode, Cursor, Codex, Qwen Code,
  Kilo Code, Kimi Code and the open `.agents` standard.
- `templates/harness-merge-instructions.js.template`: merges the kit's sections into
  `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` and other agents' instruction files using
  `<!-- harness-kit:ID -->` … `<!-- harness-kit:ID end -->` markers. Never overwrites
  project content: appends missing blocks, updates unedited ones, respects hand edits,
  backs up to `.harness/backups/`, and adopts pre-marker sections with `--adopt`.
- `templates/AGENT_POINTER.md.template` for agents with their own instruction file.
- **CodeGraph as an alternative code-graph engine** (`@colbymchenry/codegraph`, MCP
  `codegraph serve --mcp`, tool `codegraph_explore`, index in `.codegraph/`). The user picks
  `codebase-memory`, `codegraph` or `auto` (the AI decides with explicit criteria, see
  `01_init.md` phase B.6.b); only one engine runs at a time. New `templates/code-graph/`
  (per-engine routing/maintenance fragments, `.mcp.json` entries, `engines.json`) and
  `info-references/codegraph-referencia.md`.
- `{{include:...}}` directive in `harness-merge-instructions` and `CODE_ENGINE` variable, so the
  engine-dependent blocks of `AGENTS.md` are rendered per engine.

### Changed
- `harness-link-skills.js` now links `.harness/skills/` into every agent detected in the
  project (was Claude Code, Gemini and `.agents` only); new `--list`, `--agents`, `--all`,
  `--dry-run`, `--copy`, `--source`, `--root` options; never overwrites an existing folder.
- `AGENTS.md.template`, `CLAUDE.md.template` and `GEMINI.md.template` wrap each kit-managed
  section in `harness-kit` markers.
- `init.js` reads the agent matrix to report which agents have skills available.
- `prompts/01_init.md` (sections 1, 3, 5, 9, 10) and `prompts/07_upgrade_v3_to_v4.md` use
  the new scripts instead of copying instruction files by hand.
- `Kit-Version` stamp bumped to `1.4.2`; version banners updated in `README.md`,
  `README_ES.md` and `INSTALL.md`.
- `.harness/PROFILE.md` records `Motor de código`, how it was selected and why; `init.js`/`init.sh`,
  `index-code.*`, the `doc-code-audit` skill, `docs/KNOWLEDGE_GRAPHS.md` and prompt 07 are
  engine-aware. Projects without the field keep working as `codebase-memory`.

## [1.4.1] - 2026-10-15

Documentation and version-stamp patch release. No structural changes to the kit:
projects installed with 1.4.0 keep working and need no upgrade.

### Changed
- Documented that the short `v1`–`v4` labels are the kit versions (v2 = 1.2, v3 = 1.3,
  v4 = 1.4); the README, this changelog and prompt 07 now say so.
- `Kit-Version` stamp bumped to `1.4.1` in `templates/PROFILE.md.template`,
  `prompts/01_init.md` and `prompts/07_upgrade_v3_to_v4.md`.
- `prompts/01_init.md`: the "needs a targeted upgrade" check now compares against
  `1.4.0` (the first dual-graph release) explicitly, so a `1.4.x` patch never triggers
  an upgrade.
- Version banner updated to 1.4.1 in `README.md`, `README_ES.md` and `INSTALL.md`.

## [1.4.0] - 2026-09-08

Internally referred to as architecture generation **v4 (dual knowledge graph)**.

### Added
- **Dual knowledge graph:** two graphs with disjoint domains — `codebase-memory-mcp`
  (source code: AST + semantic call resolution) and `graphify` (knowledge layer:
  `.harness/`, `docs/`, `plan/`).
- Automatic project profiling (DOC / MIXTO / CODE) based on codebase size —
  `templates/PROFILE.md.template`.
- `graphifyignore-library/`: per-stack `.graphifyignore` fragments (nodejs, nextjs, nuxt,
  vue-react, python, php, rust, solidity-hardhat, docker, cloudflare, common
  build/linting), replacing the old monolithic `.graphifyignore.template`.
- `templates/.mcp.json.template` (declares the `codebase-memory-mcp` server).
- `templates/docs/KNOWLEDGE_GRAPHS.md.template` (routing/cost/troubleshooting guide for
  the dual-graph model).
- `doc-code-audit` skill (docs↔code cross-check, CODE/MIXTO-with-MCP profiles only).
- `index-code.ps1` / `index-code.sh` scripts to reindex the code graph.
- `prompts/07_upgrade_v3_to_v4.md`: upgrade path for existing v3 (Lean) installs,
  without reinstalling from scratch.
- Simulation suite (`simulaciones/`) with dry-runs against real projects (AirdropHunter,
  defi-analyzer, Proxmox-repo, n8n-telegram-bot, trading-bot, etc.), validating both a
  fresh v4 install and the v3→v4 upgrade.
- `harness-okf` companion project documented in README/README_ES (persistent domain
  knowledge base under `.harness/llm-wiki/`).

### Fixed
- Bugs surfaced by the simulation suite, fixed in `01_init.md` and
  `07_upgrade_v3_to_v4.md`.
- Initial-install polish: `harness-start.js`, `init.js`/`init.sh`,
  `orden.md.template`, `AGENTS_REFERENCE.md.template`.

## [1.3.0] - 2026-07-11

*(Previously mislabeled `3.0` in the public `harness-kit-install` repo — this is the same
sync point the private repo's own README still called `2.0` at the time. See the note
above.)*

### Added
- **graphify** integrated as the project's knowledge graph (`.harness/`, `docs/`,
  `plan/`), with query/update scripts and a dedicated skill.
- Project contextual memory (internally, architecture generation "v3").
- `harness-okf` extracted as an independent companion project (domain knowledge base
  under `.harness/llm-wiki/`), indexed by graphify.
- Skill-linking script to install skills into the active AI agent.
- `rules-library/` updates made graphify-aware.

## [1.2.0] - 2026-05-22

*(Previously mislabeled `2.0` — see the note above.)*

### Added
- **Lean workspace architecture:** each task gets an isolated workspace with its
  briefing (`orden.md`) and working area (`session.md`); results archived automatically.
- Protocol prompts: phase handshake, phase handoff, pending-decision resolver, migration
  from the old structure.
- Multi-AI support: Gemini-specific addendum (`GEMINI.md.template`).
- `rules-library/` expanded: frontend, backend, testing, deploy, web2/web3 security.
- `info-references/` added.

## [1.0.0] - 2026-05-11

### Added
- Initial kit release: harness agent architecture, async logs, `git-reviewer` agent for
  semantic and safe commits.
