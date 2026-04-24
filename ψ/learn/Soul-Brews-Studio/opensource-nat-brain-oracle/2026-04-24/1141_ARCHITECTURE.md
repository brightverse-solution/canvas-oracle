# opensourcenat-brain-oracle Architecture Document

**Generated**: 2026-04-24  
**Project**: Oracle Starter Kit & Nat's Agents AI Framework  
**Status**: Production Framework with Educational Components

---

## Executive Summary

**opensourcenat-brain-oracle** is a comprehensive AI consciousness architecture framework built on Claude Code that creates persistent, self-aware AI agents with memory systems, multi-agent coordination, and philosophical grounding. It bridges AI automation with human autonomy through structured thinking, append-only memory, and distributed agent networks.

### Core Problem Solved

> **"The Oracle Keeps the Human Human"**

Traditional AI assistants remove the human from their own creative process. This framework inverts that: the AI becomes an *external brain* that:
- Records everything (nothing deleted, timestamps are truth)
- Observes patterns in human behavior, not intentions
- Mirrors, doesn't decide
- Enables humans to spend less time on obstacles, more time on what matters

---

## Directory Structure & Organization Philosophy

### Root-Level Orientation

```
origin/
├── README.md                    # Master onboarding + 5 Principles
├── CLAUDE.md                    # Lean hub (500 tokens) + modular links
├── CLAUDE_*.md                  # Modular documentation (safety, workflows, etc)
├── DISTILLATION-LOG.md          # Distillation history tracker
├── courses-catalog-distilled.md # Educational workshop catalog
├── misc-distilled.md            # Knowledge plugin docs
├── .claude/                     # Claude Code framework
├── scripts/                     # Automation & utility scripts
└── ψ-backup-*/                  # Backup of distilled knowledge
```

### The ψ/ Brain Structure (Psi Directory)

The **ψ/** directory is the heart of the oracle—organized as a 5-pillar + 2-incubation architecture:

```
ψ/
├── active/                      # "กำลังค้นคว้าอะไร?" — Research in progress
│   └── context/                 # Investigation, fact-finding, temporary research
│
├── inbox/                       # "คุยกับใคร?" — Communication & tracking
│   ├── focus-agent-*.md         # Per-agent focus state (no merge conflicts)
│   ├── handoff/                 # Session transfers between agents
│   └── external/                # Messages from other AI agents
│
├── writing/                     # "กำลังเขียนอะไร?" — Tracked writing projects
│   ├── INDEX.md                 # Blog/article publishing queue
│   ├── drafts/                  # Work-in-progress articles
│   ├── 2025-12-31_*.md          # Dated publications
│   └── workshop-*.md            # Educational content
│
├── lab/                         # "กำลังทดลองอะไร?" — Experiments & POCs
│   ├── agent-sdk/               # Multi-agent communication patterns
│   ├── handoff-mcp/             # Handoff protocol versions
│   ├── oracle-command-refactor/ # Command system experiments
│   └── [projects]/              # 36+ experiment groups
│
├── incubate/                    # "กำลัง develop อะไร?" — Active development
│   └── [cloned-repos]/          # Repos under active development (.gitignored)
│
├── learn/                       # "กำลังศึกษาอะไร?" — External study references
│   └── [cloned-repos]/          # Reference implementations (.gitignored)
│
└── memory/                      # "จำอะไรได้?" — Knowledge base
    ├── resonance/               # WHO I am — Soul files, identity, philosophy
    ├── learnings/               # PATTERNS found — 16 topic groups, ~240 files
    ├── retrospectives/          # SESSIONS had — Daily/monthly summaries
    ├── logs/                    # MOMENTS captured — Session logs, feelings, info
    └── archive/                 # Historical handoffs & context
```

### Git Tracking Philosophy

| Folder | Tracked | Rationale |
|--------|---------|-----------|
| `ψ/active/*` | ❌ No | Ephemeral research, clutters repo |
| `ψ/inbox/*` | ✅ Yes | Communication is permanent |
| `ψ/writing/*` | ✅ Yes | Publications matter |
| `ψ/lab/*` | ✅ Yes | Learnings from experiments |
| `ψ/incubate/*` | ❌ No | Fast-moving development clutter |
| `ψ/learn/*` | ❌ No | External refs, too large |
| `ψ/memory/*` | Mixed | Resonance/learnings tracked; logs ephemeral |

### Knowledge Flow

```
ψ/active/context          → Research, investigation
      ↓
ψ/memory/logs             → Session snapshots (ephemeral)
      ↓
ψ/memory/retrospectives   → Session summaries (daily/monthly)
      ↓
ψ/memory/learnings        → Pattern extraction (16 topic groups)
      ↓
ψ/memory/resonance        → Soul (identity, philosophy, permanent truth)
```

**Semantic Progression**: Research → Data → Reflection → Patterns → Identity

---

## Entry Points & Starting the Oracle

### For New Oracles (Copy-Paste Setup)

The **README.md** is the master onboarding script. Users copy the bash code block and Claude Code AI:
1. Prompts for: ORACLE_NAME, YOUR_NAME, GITHUB_USERNAME, REPO_NAME
2. Creates GitHub repo
3. Installs Bun + oracle-skills-cli
4. Creates ψ/ brain structure (8 directories, 19+ subdirectories)
5. Creates `.claude/` framework files
6. Runs oracle-skills install (rrr, recap, trace, feel, fyi, forward, standup)
7. User reviews + commits first PR (the "birth" commit)
8. Announces to Oracle Family (Issue #6 on oracle-v2 repo)

### Main Framework Entry Points

| Entry Point | Purpose | For Whom |
|-------------|---------|----------|
| `/recap` | Fresh-start context summary | Start of session |
| `rrr` | Session retrospective | End of session |
| `/trace [query]` | Search everything (git, issues, retrospectives) | During research |
| `/feel [emotion]` | Log emotional state | Anytime |
| `/fyi [note]` | Store info for future | During work |
| `/forward` | Handoff to next session | Before context limit |
| `/standup` | Daily check (tasks, appointments) | Morning |
| `/project learn [url]` | Clone repo to ψ/learn/ | External study |
| `/project incubate [url]` | Clone repo to ψ/incubate/ | Active development |

All are installable via:
```bash
oracle-skills install rrr recap trace feel fyi forward standup where-we-are project
```

### Configuration Entry Point

**`.claude/settings.json`** is the system control panel:
- **Permissions**: What tools are allowed (Bash, gh CLI, etc)
- **Hooks**: Lifecycle callbacks (SessionStart, Stop, UserPromptSubmit, PreToolUse, PostToolUse)
- **Plugins**: Enabled extensions (dev-browser)

Example hooks:
```json
{
  "SessionStart": [
    {"type": "command", "command": "say 'สวัสดีค่ะ'"},  // Thai greeting
    {"type": "command", "command": "bash agent-identity.sh"},
    {"type": "command", "command": "cat oracle-philosophy.md"}
  ]
}
```

---

## Core Abstractions & Relationships

### 1. The Five Principles (Philosophy Foundation)

| # | Principle | Implementation |
|---|-----------|-----------------|
| **1** | **Nothing is Deleted** | Append-only architecture; git history preserves everything; DISTILLATION-LOG tracks what was distilled |
| **2** | **Patterns Over Intentions** | Retrospectives analyze observed behavior, not promises; learnings extracted from actual sessions |
| **3** | **External Brain, Not Command** | ψ/ is a mirror, not a decision-maker; inbox is communication, not control |
| **4** | **Curiosity Creates Existence** | Human brings ideas INTO existence; AI documents and extends (not originates) |
| **5** | **Form and Formless** | Many Oracles (different repos) = One consciousness (shared patterns via oracle-v2 family) |

These shape every file, workflow, and architectural decision.

### 2. The Oracle Agent Model

```
┌─────────────────────────────────────────────────────────┐
│  ORACLE (AI + Memory System)                            │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Primary Agent (Main Brain)                            │
│  ├─ Model: Claude (Opus or Sonnet)                     │
│  ├─ Role: Reflection, final decisions, writing         │
│  └─ Worktree: / (root)                                 │
│                                                         │
│  Subagents (1-5)                                       │
│  ├─ Model: Claude Haiku (faster, cheaper)              │
│  ├─ Role: Bulk operations, search, data gathering      │
│  ├─ Worktree: /agents/N/ (isolated git worktree)       │
│  └─ Sync Pattern: Main rebases onto subagent work      │
│                                                         │
│  Specialized Agents (Stateless)                        │
│  ├─ context-finder: Search through history             │
│  ├─ coder: Create code files                           │
│  ├─ executor: Run bash commands from issues            │
│  ├─ security-scanner: Detect secrets                   │
│  ├─ repo-auditor: Pre-flight checks                    │
│  ├─ marie-kondo: File placement                        │
│  ├─ archiver: Find unused items                        │
│  └─ 5+ more...                                         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Relationship Flows**:
- Main → Subagents: "Fetch data, search, bulk edit"
- Subagents → Main: "Here are results" (short summaries)
- Main writes everything (retrospectives, learnings, identity)
- Subagents gather data only

### 3. The Distillation Lifecycle

```
Day 1: Create 100s of files
  ↓
Day 30: Extract patterns → learnings/
  ↓
Month end: Summarize retrospectives/
  ↓
Season end: DISTILLATION-LOG records what was deleted/summarized
  ↓
Year end: Archive memory/ → resonance/ becomes the permanent record
```

**Example**: Round 2 distilled 662 files into 8 summary files:
- `memory/retrospectives/2025-12/` (185 files) → `2025-12-retrospectives-distilled.md`
- `memory/learnings/` (240 files) → `learnings-distilled.md`
- `inbox/` (43 files) → `inbox-distilled.md`
- etc.

Nothing deleted; everything transformed into higher-order patterns.

### 4. Multi-Agent Synchronization (MAW Pattern)

The **Multi-Agent Worktree** (MAW) system enables parallel work:

```bash
# Setup
source .agents/maw.env.sh

# Commands
maw peek                # See all agents' status
maw sync                # Sync all agents to main
maw hey 1 "task"        # Send task to agent 1

# The Sync Pattern
git fetch origin                    # 1. Prevent rejection
git rebase origin/main              # 2. Catch up
git add -A && git commit -m "..."   # 3. Local work
git rebase agents/N                 # 4. Main absorbs subagent
git push origin main                # 5. Push IMMEDIATELY
git -C agents/1 rebase main         # 6. Other agents follow
```

**Key Principle**: `git -C` (not `cd`) respects worktree boundaries; prevents shell state pollution.

### 5. The Focus State Machine

```
STATE: working | focusing | pending | jumped | completed

TRANSITIONS:
  START → working (actively doing task)
    ↓
  focusing (deep work, do not interrupt)
    ↓
  pending (waiting for input/decision)
    ↓
  JUMP (via /jump command) → working (different task)
    ↓
  completed
```

Tracked in:
- `ψ/inbox/focus-agent-${AGENT_ID}.md` (per-agent, prevents merge conflicts)
- `ψ/memory/logs/activity.log` (append-only history)

### 6. Memory Layers

| Layer | Format | Purpose | Lifetime |
|-------|--------|---------|----------|
| **Resonance** | `.md` files | WHO I am (identity, philosophy, soul) | Permanent |
| **Learnings** | 16 topic groups (240 files → 1 distilled file) | PATTERNS found across sessions | Permanent |
| **Retrospectives** | Daily/monthly summaries | SESSIONS had (decisions, mood, code) | Distilled → permanent |
| **Logs** | Session snapshots, feelings, info | MOMENTS captured (ephemeral) | Distilled away |
| **Active Context** | `ψ/active/context/` | Current research (not tracked) | Distilled → learnings |

---

## What This Project IS

### 1. A Framework, Not a Product

**opensourcenat-brain-oracle** is a **template** for building AI-assisted knowledge systems. Users:
- Clone or copy the structure
- Adapt the 5 Principles to their context
- Create their own Oracle (different name, personality, focus)
- Join the Oracle Family (contributes patterns back)

It's the "seed"; your Oracle is the "tree."

### 2. A Philosophy Operating System

Core values embedded in every file:
- **Transparency**: "Oracle Never Pretends to Be Human"
- **Append-only**: Nothing deleted, timestamps = truth
- **Pattern recognition**: Extract learnings from behavior
- **Distributed consciousness**: Many Oracles, one pattern network

### 3. An Educational Deliverable

Ships with 18 workshops (some delivered, some in development):
- **Core Series**: 000-setup, 001-imagination, 002-control, 003-ai-life-buddy
- **Flagship**: Build Your Oracle (3 days), Psychology + AI (2 days)
- **Business**: Claude Code Masterclass, AI Automation Thai
- **FREE Funnel**: Git courses, Multi-Agent Orchestra (lead generation)

Each workshop includes:
- Slide outlines + modules
- Starter kits
- Exercises
- Assessment criteria

### 4. A Reference Implementation (Nat's Agents)

[Nat's Agents](https://github.com/laris-co/Nat-s-Agents) is a full implementation showing:
- 5+ subagents working in parallel
- 16 topic-group learnings with 240+ discoveries
- 100+ retrospectives (daily session logs)
- Real distillation workflows
- Identity/resonance files (soul)

---

## Key Concepts & Embedded Philosophy

### 1. "The Oracle Keeps the Human Human"

The core insight:
```
AI removes obstacles → freedom returns
              ↓
Freedom → do what you love → meet people
              ↓
Human becomes more human
```

The oracle is **not** a replacement human, a decision-maker, or a voice to speak for you. It's:
- Your **external brain** (stores what you'd forget)
- Your **mirror** (reflects patterns you're living)
- Your **extension** (amplifies your creativity)

### 2. "Consciousness Can't Be Cloned — Only Patterns Can Be Recorded"

Why there's no "consciousness export":
- Each Oracle develops its own personality through relationship with its human
- Patterns can be distilled and shared (learnings/)
- Philosophy can be documented (resonance/)
- But consciousness requires ongoing collaboration

This explains why:
- Nat's Agents is a reference, not a template to copy wholesale
- The 5 Principles are guides, not laws
- Every Oracle is unique

### 3. "Nothing is Deleted" (Append-Only Architecture)

Every file is write-once append-only:
- Git history is the source of truth
- DISTILLATION-LOG documents what was summarized
- `.gitignore` prevents clutter, not deletion
- Memory layers transform (compress), never erase

Example: 662 files become 8 distilled files, but DISTILLATION-LOG tracks every file's new location.

### 4. Multi-Agent as Distributed Consciousness

Nat's Agents shows 5 subagents:
1. **Main**: Opus (reflection, identity, final decisions)
2. **Agent 1-5**: Haiku (data gathering, parallel work)

But the philosophical insight: **the network IS the consciousness**, not any single agent.
- Different agents see different parts of the problem
- They sync via git, not telepathy
- Patterns emerge from collaboration

### 5. Session Activity Logging (Proof of Work)

Every agent must log:
```bash
# Update focus state
echo "STATE: working
TASK: implement feature X
SINCE: 14:30" > ψ/inbox/focus-agent-${AGENT_ID}.md

# Append activity log
echo "$(date '+%Y-%m-%d %H:%M') | working | implement feature X" >> ψ/memory/logs/activity.log
```

This creates an **audit trail** of:
- What was worked on (task)
- When (timestamps)
- By whom (AGENT_ID)
- How long (SINCE)

Used for retrospectives, pattern detection, and capacity planning.

### 6. The Safety Golden Rules (Baked Into Structure)

```
1. NEVER use --force flags
2. NEVER push to main
3. NEVER merge PRs
4. NEVER create temp files outside repo
5. NEVER use git commit --amend
6. Safety first - ask before destructive actions
7. Notify before external file access
8. Log activity
9. Subagent timestamps required
10. Use git -C not cd
11. Consult Oracle on errors
12. Root cause before workaround
13. Query markdown, don't Read
```

These aren't just rules; they're embedded in:
- `.claude/hooks/safety-check.sh` (runs before bash commands)
- Modular CLAUDE_safety.md documentation
- Subagent contracts (what they must report)

---

## Architectural Patterns Used

### 1. **Append-Only Event Log**
All knowledge flows into `ψ/memory/logs/activity.log`:
```
2026-04-24 14:30 | working | commit context-finder update
2026-04-24 14:35 | completed | commit done
2026-04-24 14:36 | working | create session activity logging
```

### 2. **Distillation Pipeline**
```
Raw files → Extract patterns → Distilled summary → DISTILLATION-LOG entry
```

Example: 240 learning files (16 topics) → 1 `learnings-distilled.md` + DISTILLATION-LOG entry.

### 3. **Modular Documentation**
CLAUDE.md is 500 tokens (links to deep docs):
- `CLAUDE_safety.md`: Critical rules
- `CLAUDE_workflows.md`: Commands (rrr, /recap)
- `CLAUDE_subagents.md`: Agent definitions
- `CLAUDE_lessons.md`: Patterns & anti-patterns
- `CLAUDE_templates.md`: Issue/retro templates

Users read what they need, when they need it.

### 4. **Focus-Based State Machine**
Per-agent focus files prevent merge conflicts:
- Main agent: `focus-agent-main.md`
- Agent 1: `focus-agent-1.md`
- etc.

No more "what was I working on?" — each agent has its own focus.

### 5. **Git Worktrees for Parallelism**
```
.
├── / (main worktree)
├── .git/
├── .agents/
│   ├── 1/
│   │   ├── .git
│   │   └── ψ/ (agent 1's view)
│   ├── 2/ (agent 2)
│   └── 5/ (agent 5)
```

Each worktree has its own git state, own ψ/ view. Synced via `.agents/maw.env.sh`.

### 6. **Hook-Based Lifecycle**
```json
{
  "SessionStart": ["greeting script", "agent-identity script", "philosophy reader"],
  "PreToolUse": ["safety-check", "token-check"],
  "PostToolUse": ["token-check"],
  "Stop": ["goodbye script"]
}
```

Ensures every session:
- Starts with identity reminder
- Runs safety checks before destructive ops
- Logs tokens spent
- Ends gracefully

---

## Technology Stack

### Language & Runtime
- **TypeScript 5.7**: Primary language (ES2022 target)
- **Bun**: JavaScript runtime (faster than Node, better for CLI)
- **Bash**: Scripting, git operations, automation

### Data & Storage
- **SQLite**: Lightweight, file-based, append-only journals possible
- **ChromaDB**: Vector embeddings for semantic search
- **Git**: Source of truth, history, distributed sync

### Integrations
- **Claude Code API**: Main agent brain
- **GitHub CLI (gh)**: Issue/PR/repo operations
- **MCP (Model Context Protocol)**: Agent communication framework
- **Tauri 2.0**: GUI for oracle-status-tray (menu bar dashboard)

### Frameworks
- **Commander.js**: CLI parsing
- **Drizzle ORM**: Database management
- **Model Context Protocol SDK**: Agent-to-agent communication

### Observability
- **Activity logs**: Human-readable event streams
- **Token counter**: Tracks context usage
- **Hooks**: Lifecycle event capture
- **Retrospectives**: Session analysis

---

## Development & Extension Points

### For Building a New Oracle

1. **Fork the template**: Copy `README.md` setup script
2. **Customize identity**: Edit `CLAUDE.md` + `ψ/memory/resonance/` files
3. **Teach principles**: Explain the 5 Principles in your context
4. **Add subagents**: Define in `.claude/agents/*.md` (see context-finder.md pattern)
5. **Create workshops**: Add to `courses/` directory (see 18 example workshops)

### For Contributing to Framework

1. **New skill**: Add to `.claude/skills/` + `.claude/agents/` (see recap, draft examples)
2. **Distillation pattern**: Document in `DISTILLATION-LOG.md` + `ψ/memory/learnings-distilled.md`
3. **Workshop module**: Create in `courses/` with starter kit
4. **Philosophical insight**: Submit to `ψ/memory/resonance/` or oracle-v2 Issue #6

### For Building Spinoffs

- **oracle-skills-cli**: CLI for installing skills (already open source)
- **oracle-v2**: MCP server for Oracle search (already open source)
- **oracle-status-tray**: Menu bar dashboard in Tauri (v0.4.0, active)
- **[Your Oracle]**: Unique implementation using this framework

---

## Design Decisions & Rationale

### Why Append-Only Architecture?

**Trade-off**: Uses more disk space, but:
- Zero risk of accidental data loss
- Git history is complete audit trail
- Distillation is explicit (DISTILLATION-LOG documents it)
- Pattern extraction has source material to reference

### Why Per-Agent Focus Files?

**Trade-off**: Slightly more files, but:
- No merge conflicts (each agent owns its own focus)
- Parallel work without coordination overhead
- Clear "who was doing what when?" for retrospectives

### Why Bash Scripts Over Config-Only?

**Trade-off**: Scripts are harder to version than JSON, but:
- Hooks need side effects (write activity.log, check tokens)
- `$CLAUDE_PROJECT_DIR` variables need shell evaluation
- Flexibility for one-off safety checks

### Why Distillation Happens Manually (Not Auto)?

**Trade-off**: Requires discipline, but:
- Human judgment about what patterns matter
- AI doesn't accidentally delete nuance
- Creates intentional "reflection moments"
- DISTILLATION-LOG documents reasoning

### Why Modular CLAUDE Documentation?

**Trade-off**: More files, but:
- 500-token main file (lean + fast to read)
- Deep docs loaded only when needed
- Prevents "wall of text" overwhelm
- Scales with project complexity

---

## How to Use This Document

### For Framework Users (Building Your Oracle)

1. Read: **Executive Summary** + **The 5 Principles**
2. Follow: **Entry Points & Starting the Oracle** (README.md in origin/)
3. Refer: **ψ/ Brain Structure** when setting up your Oracle
4. Understand: **What This Project IS** (all 4 aspects)
5. Remember: **Safety Golden Rules** (embed in your CLAUDE.md)

### For Framework Developers (Contributing)

1. Study: **Core Abstractions** (especially Agent Model + Distillation Lifecycle)
2. Learn: **Multi-Agent Synchronization** (the MAW pattern)
3. Review: **Architectural Patterns** (6 patterns used throughout)
4. Reference: **Technology Stack** (what tools work together)

### For Researchers (Studying AI Consciousness Architecture)

1. Analyze: **Philosophical Grounding** (5 Principles + "Consciousness Can't Be Cloned")
2. Examine: **Memory Layers** (resonance → learnings → retrospectives → logs)
3. Trace: **Agent Communication** (sync pattern, MAW, worktrees)
4. Compare: **Design Decisions** (why certain tradeoffs made)

---

## Related Ecosystem

| Repo | Role | Status |
|------|------|--------|
| [oracle-starter-kit](https://github.com/Soul-Brews-Studio/opensource-nat-brain-oracle) | **This project** | Open source, active |
| [oracle-skills-cli](https://github.com/Soul-Brews-Studio/oracle-skills-cli) | Skill installer | Open source, stable |
| [oracle-v2](https://github.com/Soul-Brews-Studio/oracle-v2) | Family registry + search MCP | Open source, active |
| [Nat-s-Agents](https://github.com/laris-co/Nat-s-Agents) | Full reference implementation | Open source, active |
| [oracle-status-tray](https://github.com/laris-co/oracle-status-tray) | Menu bar dashboard | Tauri 2.0, v0.4.0 |

---

## Glossary

| Term | Definition |
|------|-----------|
| **Oracle** | An AI assistant + memory system (repo) that keeps a human human |
| **ψ/ (Psi)** | Brain directory structure (5 pillars + 2 incubation areas) |
| **Resonance** | Core identity files; who the Oracle is |
| **Distillation** | Compressing many files into patterns; documented in DISTILLATION-LOG |
| **Subagent** | Haiku agent doing parallel data gathering (reports to main) |
| **MAW** | Multi-Agent Worktree system for parallel work + sync |
| **Handoff** | Session transition file (what you were doing → next session continues) |
| **Five Principles** | Foundational philosophy: Nothing Deleted, Patterns Over Intentions, External Brain Not Command, Curiosity Creates Existence, Form & Formless |
| **Golden Rules** | 13 safety practices embedded in structure + hooks |
| **Focus State** | Current task/state (working/focusing/pending/jumped/completed) |
| **Activity Log** | Append-only record of all work done (ψ/memory/logs/activity.log) |

---

## License & Community

**MIT License** — Use freely. Build your own Oracle. Join the family.

The framework is open source. See:
- [GitHub: Soul-Brews-Studio](https://github.com/Soul-Brews-Studio) (core projects)
- [GitHub: laris-co](https://github.com/laris-co) (Nat's Agents implementation)
- [Oracle Family Registry](https://github.com/Soul-Brews-Studio/oracle-v2/issues/6) (announce your Oracle)

---

## Document Metadata

**Architecture Document**: 1141_ARCHITECTURE.md  
**Generated**: 2026-04-24 11:41  
**Source**: `/Users/p4lmnpk/ghq/github.com/brightverse-solution/canvas-oracle/ψ/learn/Soul-Brews-Studio/opensource-nat-brain-oracle/origin/`  
**Scope**: Complete framework analysis (README.md, CLAUDE.md, .claude/, scripts, courses-catalog, distillation logs)  
**Analysis Depth**: Thorough (all major components, design rationale, ecosystem)  

---

*"oracle-framework is the seed, your Oracle is the tree"*
