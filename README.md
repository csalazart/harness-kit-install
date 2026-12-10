# Harness Engineering Kit

**Give your coding agent a method: one task at a time, a written handoff and a command that proves it works.**

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)
![Node.js](https://img.shields.io/badge/node.js-required-339933)
![Platforms](https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)

**English** · [Español](README_ES.md)

[Quick start](#quick-start) · [In action](#see-it-in-action) · [Guide](QUICKSTART.md) · [Changelog](CHANGELOG.md) · [License](#license)

> Version: 1.10.0 | Updated: 2026-12-10 | [Changelog](CHANGELOG.md)

---

## Why

AI coding agents lose context between sessions, drift away from the task and report work as done
without checking it. This kit installs a harness in your project that keeps the agent on one task,
records what happened and requires verification before moving on.

---

## See it in action

The harness check fails before a task starts, so the agent stops without touching code, explains
why and proposes the fix.

![Harness failure report: failed checks table and proposed fix commands](samples/capture-full.png)

[About this sample](samples/README.md)

---

## Quick start

1. Clone the kit **outside** your project:

   ```
   git clone https://github.com/csalazart/harness-kit-install.git
   ```

2. Open your agent inside your project and ask it:

   ```
   Read <path-to-kit>/prompts/01_init.md and follow it
   ```

3. Check the result:

   ```
   node init.cjs
   ```

More detail in the [quick start guide](QUICKSTART.md).

---

## What is this kit?

This kit turns a "text generator" AI into a **responsible and autonomous engineer** that can work on a project persistently, verifiably, and without going off track.

It uses a **Workspace-based Lean architecture**: each task gets an isolated workspace with its briefing (`orden.md`) and working area (`session.md`). Sub-agents work with individual context and full code access. Results are archived automatically.

### Code engine and knowledge layer

**Source code** is served by a **code engine** (AST + semantic call resolution, reindexed
for free), or by none, depending on a project **profile** computed from the codebase's
size: **DOC** (0–20 files), **MIXTO** (21–100) or **CODE** (>100). In every profile the engine
is **optional** — `grep`/`Glob`/`Read` are the base and the harness works the same without it;
a bigger project just benefits more from one.

The **knowledge layer** (`.harness/`, `docs/`, `plan/`) has no index: it is consulted
through `.harness/context/index.md`, the OKF brain if installed (see harness-okf below)
and Grep/Read. Optional search tools (`codegraph`, `codebase-memory`, `qmd`) have one guide
each plus an index in this kit: [`docs/busqueda/INDEX.md`](docs/busqueda/INDEX.md).

The **code engine** is selectable: `codebase-memory-mcp`, `codegraph` (alternative), or
`auto`, where the AI picks the better fit for the project. Only one runs at a time; the choice is
recorded in `.harness/PROFILE.md`.

### Companion project: harness-okf

[harness-okf](https://github.com/csalazart/harness-okf) is a sibling, standalone tool
that adds a persistent **domain knowledge base** (`.harness/llm-wiki/`) — concepts,
verified sources, playbooks. It doesn't require this kit, but installs under the same
`.harness/` container and never touches `context/`, `rules/`, or `STATE.md`. If installed,
its knowledge base becomes part of the knowledge layer and is consulted directly (see the
model above).

---

## Requirements

- **Node.js** installed globally (`node -v` to verify)
- Works on **Mac, Linux and Windows** — Node.js is the only dependency

> For Node.js projects: this kit recommends **pnpm** over npm for security and performance. The initialization prompt will detect npm usage and ask you how to proceed.

---

## How to use this kit

### Option A — New project from scratch
1. Clone the kit **outside** your project (do not copy it into it) and let your agent read that folder
2. Open a chat with Claude Code in your new project
3. Ask it to read `<path-to-kit>/prompts/01_init.md` and follow it
4. The AI will ask questions if context is missing (via `questionnaire/project_discovery.md`)
5. Upon completion, you will have the full harness for your project

### Option B — Existing project without harness
1. Clone the kit outside the repository
2. Ask the agent to follow `<path-to-kit>/prompts/01_init.md` — the AI will analyze what already exists and complete what is missing. If a previous harness skeleton is detected it takes a backup first (`.harness/backups/`) and adjusts the structure in update mode (or says there is nothing to adjust)

### Option C — Add a new agent to an already harnessed project
1. Use `prompts/02_new_agent.md` with your project context
2. The AI will generate the agent file using `templates/agents/AGENT_SPECIALIST.template.md`

### Optional: shared vault for milestone notes

If you work with several agents, a Markdown folder they all share for milestone notes can help. It is only a recommendation: the kit neither needs nor configures it, and it requires neither Obsidian nor any other tool.

You enable it project by project, adding this section by hand to `AGENTS.md`, **outside** the `<!-- harness-kit:ID -->` blocks:

```markdown
## Shared vault

When you open or close a milestone, note it in `<ruta-de-tu-boveda>/Agents/<agent>/YYYY-MM-DD.md`,
under a `## <project>` heading:

- [open] ID: description
- [closed] ID: outcome. Next: next step

Never write secrets. If the folder does not respond, say so and carry on; do not create a local copy.
```

`<ruta-de-tu-boveda>` stands for the path to your vault. In a public repository, do not commit the real path: keep the placeholder and set the path in your agent's personal configuration, outside the repo.

An instruction in `AGENTS.md` can be forgotten in long sessions. If you do not want to rely on it, the kit ships an optional piece (offered at install time): a hook for Claude Code, Codex, Antigravity (`agy`) and OpenCode that records the milestone when a task is opened or closed with `harness-start`/`harness-finish` (registered with `node scripts/harness-boveda.cjs --instalar`), and the `/anotar-boveda` skill as a fallback to do it by hand without duplicates. Both read the `HARNESS_VAULT` environment variable; without it they do nothing.

---

## The 5 Principles of the Harness

1. **Single Task** — One agent, one workspace, one set of acceptance criteria. Do not advance until they pass.
2. **Handshake** — On new-session startup: run `node init.cjs` once, load minimal context (`activeContext.md`), and consult `STATE.md` / `docs/AGENTS_REFERENCE.md` on demand.
3. **Hand-off** — On completion: fill `session.md` + run `harness-finish.cjs` + commit. Always.
4. **Orchestrator first** — The orchestrator coordinates and creates workspaces. Specialists execute.
5. **Verification before advancement** — If there is no command to confirm it works, it doesn't count as done.

---

## Compatibility

Designed to work with:
- **Claude Code** (Anthropic CLI) — primary use
- **Google Antigravity (`agy`)**, **Gemini CLI (legacy)**, **OpenCode**, **Cursor**, **Codex**, **Qwen Code**, **Kilo Code**, **Kimi Code** —
  canonical skills in `.harness/skills/` are copied into each detected agent's native folder (and git-ignored there) and instruction files are merged with
  `<!-- harness-kit:ID -->` markers (agent matrix: `templates/harness-agents.json`)
- **Any LLM** with file access — using the prompts manually

---

## Kit Contents

<details>
<summary>Show the file tree</summary>

```
harness-kit-install/
├── README.md                              ← This file
├── README_ES.md                           ← Spanish version
├── LICENSE                                ← Apache License 2.0
├── NOTICE                                 ← Attribution notice
├── TRADEMARKS.md                          ← Use of the project name
├── CHANGELOG.md                           ← Release history
├── CHANGELOG_ES.md                        ← Spanish version
├── QUICKSTART.md                          ← Quick start in 5 steps
├── QUICKSTART_ES.md                       ← Spanish version
├── INSTALL.md                             ← Step-by-step install guide (Spanish)
│
├── prompts/                               ← Ready to copy-paste prompts
│   ├── 01_init.md                         ← Harness initialization (MAIN — Claude Code)
│   ├── 02_new_agent.md                    ← Create a new specialized agent
│   ├── 03_phase_handshake.md              ← Phase start protocol
│   ├── 04_phase_handoff.md                ← Phase end protocol
│   ├── 05_decision_resolver.md            ← Unlock pending critical decisions
│   ├── 06_migrate.md                      ← Migrate a project from the old Harness structure
│   ├── 07_upgrade_v3_to_v4.md             ← Upgrade an existing v3 (Lean) install to v4
│   └── 08_upgrade_1x_to_18.md             ← Migrate a project on kit 1.5/1.6 to 1.9 (what is applied / proposed / never touched)
│
├── questionnaire/
│   └── project_discovery.md               ← Questions the AI asks if context is missing
│
├── templates/                             ← Templates for control files
│   ├── CLAUDE.md.template                 ← Concise Claude Code file (imports @AGENTS.md)
│   ├── AGENTS.md.template                 ← Minimal always-loaded universal core + trigger table
│   ├── GEMINI.md.template                 ← Gemini-specific addendum (imports @AGENTS.md)
│   ├── STATE.md.template                  ← Backlog + decisions (source of truth)
│   ├── orden.md.template                  ← Task workspace briefing
│   ├── SESSION.md.template                ← Task workspace working area
│   ├── PROFILE.md.template                ← Project profile: DOC/MIXTO/CODE (v4)
│   ├── .mcp.json.template                 ← codebase-memory-mcp server declaration (v4)
│   ├── init.cjs.template                  ← Environment health & context budget check (node init.cjs [--budget])
│   ├── init.sh.template                   ← Bash-only alternative to init.cjs
│   ├── harness-start.cjs.template         ← Creates a task workspace
│   ├── harness-finish.cjs.template        ← Archives and closes a workspace
│   ├── harness-lib.cjs.template           ← Shared logic of start, finish, coherence and context budget (installed as scripts/harness-lib.cjs; the installed project also gets .harness/kit-templates/ and a git-ignored .harness/backups/)
│   ├── harness-link-skills.cjs.template   ← Copies .harness/skills/ into every detected agent (.claude, .gemini, .opencode, .cursor, .qwen, .codex, .kilocode, .kimi-code) and registers copied paths in .gitignore
│   ├── harness-link-rules.cjs.template    ← Copies path-scoped rules from .harness/path-rules/ to agents that support them (.claude/rules/) and generates INDEX.md
│   ├── path-rules/                        ← Templates for path-scoped rules (database, access, external integrations, tests)
│   ├── harness-guard-env.cjs.template     ← Guard blocking reads/edits of .env credential files (allows .env.example)
│   ├── harness-link-hooks.cjs.template    ← Registers that guard as a hook/plugin in each detected agent
│   ├── harness-merge-instructions.cjs.template ← Merges kit sections (and prunes untouched retired blocks) in AGENTS.md / CLAUDE.md / GEMINI.md / … using <!-- harness-kit:ID --> markers, never overwriting the project's own content
│   ├── harness-agents.json                ← Agent matrix (paths, detection, instruction files) read by both scripts
│   ├── AGENT_POINTER.md.template          ← "Read AGENTS.md first" file for agents with their own instruction file (QWEN.md…)
│   ├── code-graph/                        ← Code-graph engine fragments (codebase-memory | codegraph | none): AGENTS.md routing, maintenance, .mcp.json entry
│   ├── index-code.ps1/sh.template         ← Reindex the code graph (codebase-memory-mcp, v4)
│   ├── .claude/
│   │   └── settings.json.template         ← Claude Code project configuration
│   ├── agents/
│   │   ├── AGENT_00_ORCHESTRATOR.template.md  ← Orchestrator agent
│   │   └── AGENT_SPECIALIST.template.md       ← Generic specialist agent
│   ├── context/                           ← .harness/context/ templates (index, activeContext, progress, …)
│   ├── docs/
│   │   └── AGENTS_REFERENCE.md.template   ← On-demand extended reference (roles, workflow, repo map, knowledge search)
│   └── skills/
│       ├── doc-code-audit/                ← Docs↔code cross-check skill (v4, only when a code engine was installed)
│       ├── load-memory/SKILL.md
│       └── update-memory/SKILL.md
│
├── rules-library/                         ← Technology rules library
│   ├── agent-git-reviewer.md              ← Semantic and safe commits
│   ├── contract-solidity.md
│   ├── contract-rust-anchor.md
│   ├── frontend-nextjs.md
│   ├── frontend-react.md
│   ├── frontend-vue.md
│   ├── frontend-nuxt.md
│   ├── backend-nodejs.md
│   ├── backend-python.md
│   ├── backend-php-laravel.md
│   ├── backend-php-oop.md
│   ├── backend-php-symfony.md
│   ├── testing-jest.md
│   ├── testing-hardhat.md
│   ├── deploy-docker.md
│   ├── deploy-blockchain.md
│   ├── security-web3.md
│   └── security-web2.md
```

</details>

---

## Version labels

> **Version labels:** the short labels used across this kit (`v2`, `v3`, `v4`, e.g. in
> `prompts/07_upgrade_v3_to_v4.md`) are the same numbering as the kit version: **v2 = 1.2,
> v3 = 1.3, v4 = 1.4**. Wherever you read "v4", read "1.4" — a "v3→v4 upgrade" is a
> "1.3→1.4 upgrade". Details in the [Changelog](CHANGELOG.md).

---

## License

[Apache License 2.0](LICENSE). Use it, copy it, modify it and adapt it, commercially too.

If you redistribute the kit or a work derived from it, include the [LICENSE](LICENSE), keep the
attribution in [NOTICE](NOTICE) and mark the files you changed. The license does not cover the project name: see
[TRADEMARKS.md](TRADEMARKS.md).

Versions up to 1.8.0 were released under the MIT license.
