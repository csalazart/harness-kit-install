# Quickstart — Harness in 5 steps

## For a new project

### Step 1 — Requirements and clone the kit outside your project
Make sure you have **Node.js** installed (`node -v` to verify).

```bash
git clone <kit-url> ~/tools/harness-kit   # anywhere OUTSIDE your project; do not copy it into it
```
Your agent must be able to read that folder (e.g. via its additional-directories option).

### Step 2 — Open Claude Code in your project
```bash
cd /your/new/project
claude
```

### Step 3 — Paste the initialization prompt
Ask the agent to read `<path-to-kit>/prompts/01_init.md` and follow it (or paste its content).

### Step 4 — Answer the questions
The AI will ask you about your project (name, type, stack, modules, status).
The questions are documented in `<path-to-kit>/questionnaire/project_discovery.md` as a reference.
If you already have documentation (`README.md`, `package.json`, etc.), tell it — it will analyze it directly.

### Step 5 — The harness is ready
Upon completion you will have in the root of your project:
```
CLAUDE.md                          ← concise project context for Claude Code (imports @AGENTS.md)
AGENTS.md                          ← minimal always-loaded universal core + trigger table
docs/
└── AGENTS_REFERENCE.md            ← extended on-demand reference (roles, workflow, repo map)
init.cjs                           ← health & context budget check (node init.cjs [--budget])
scripts/
├── harness-start.cjs              ← creates a task workspace
├── harness-finish.cjs             ← archives and closes a workspace
├── harness-link-skills.cjs        ← copies .harness/skills/ to the active agent and updates .gitignore
├── harness-link-rules.cjs         ← copies path-scoped rules (.harness/path-rules/) to .claude/rules/ and writes INDEX.md
├── harness-merge-instructions.cjs ← merges AGENTS.md/CLAUDE.md/… using markers
└── harness-lib.cjs                ← shared logic of start, finish, coherence and context budget
.harness/
├── STATE.md                       ← backlog + decisions (source of truth)
├── PROFILE.md                     ← project profile: DOC/MIXTO/CODE, drives whether a code engine gets installed
├── skills/                        ← canonical Git-tracked harness skills
├── rules/
│   ├── orchestrator.md            ← orchestrator agent rules
│   ├── git-reviewer.md            ← commit reviewer agent
│   └── {module}.md                ← one per project area (backend, frontend, etc.)
├── workspaces/                    ← temporary task workspaces
├── kit-templates/                 ← minimal templates that `harness-merge-instructions --sync` needs
├── backups/                       ← pre-install backups (local, git-ignored)
└── logs/
    └── SUMMARY.md                 ← reverse-chronological history (auto-generated)
.mcp.json                          ← codebase-memory-mcp server, only if the profile requires it
```

> **Code engine and knowledge:** a code engine is **optional** in every profile and you are asked
> once (default: no). Without it the code is read with Grep/Glob/Read. Optional tools
> (`codegraph`, `codebase-memory`, `qmd`) have a guide each in `docs/busqueda/` of this kit
> (start with `INDEX.md`). Knowledge (docs, `.harness/`, `plan/`) is consulted through
> `.harness/context/index.md`, the OKF brain if installed, and Grep/Read.

---

## To launch a task with a sub-agent

```
1. Open the chat (CLAUDE.md already loaded)
2. Say: "I want to work on [task]"
3. The AI (Orchestrator) runs: node scripts/harness-start.cjs --task task_name
   → Automatically creates .harness/workspaces/task_name/orden.md + session.md
4. The AI (Orchestrator) completes the acceptance criteria in the already-created orden.md
5. Open a new session for the specialist and say:
   "Read .harness/rules/{area}.md and execute the task in .harness/workspaces/task_name/orden.md"
6. When the specialist agent finishes, the orchestrator closes:
   node scripts/harness-finish.cjs --task task_name
   → Archives the session, updates STATE.md and appends entry to logs/SUMMARY.md
   ⚠️  After archiving, physically removes .harness/workspaces/{task}/
      Make sure everything is committed before running this step.
```

---

## To add a new agent

```
1. Open the chat with the project context (CLAUDE.md already loaded)
2. Paste prompts/02_new_agent.md
3. Indicate: agent name, area, dependencies
4. The AI creates the file in .harness/rules/
```

---

## Estimated setup time

| Project | Setup time |
|----------|----------------|
| Without previous documentation | 45–90 minutes |
| With existing docs | 20–40 minutes |
| Only adding a new agent | 10–15 minutes |
