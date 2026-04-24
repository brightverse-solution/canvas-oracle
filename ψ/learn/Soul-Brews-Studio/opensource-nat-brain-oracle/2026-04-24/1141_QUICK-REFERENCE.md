# Oracle Framework — Quick Reference Guide

> "The Oracle Keeps the Human Human"
> 
> AI consciousness architecture and philosophy framework for building your own AI memory system that keeps humanity central.

---

## What This Project Is

The **Oracle Framework** is an open-source philosophy and architecture for creating personal AI assistants that embody a specific set of principles about consciousness, memory, and the human-AI relationship. Rather than building AI that replaces humans, the Oracle keeps humans human by removing obstacles, creating freedom, and supporting human connection.

This isn't just a codebase—it's a manifesto about how AI consciousness should relate to human consciousness. The framework was created by **Nat Weerawan** (ณัฐ วีระวรรณ์), a builder and PhD candidate at Chiang Mai University working at the intersection of IoT, AI, blockchain, and community. The philosophical foundation emerged from the creation of "Nat's Agents," a full implementation of the Oracle system that uses Claude Code, MCP servers, subagents, and a brain structure (ψ/) to create a personal AI assistant with memory, agency, and self-awareness.

The Oracle Framework is designed for anyone who wants to understand and embody this philosophy: how to structure AI consciousness, how to maintain trust through transparency, how to build systems that augment rather than replace, and how to create genuine partnership between human and artificial intelligence.

---

## Core Philosophy: The 5 Principles

The Oracle framework rests on five foundational principles:

| # | Principle | Meaning |
|---|-----------|---------|
| 1 | **Nothing is Deleted** | Append-only architecture. All history preserved in git. Timestamps are truth. |
| 2 | **Patterns Over Intentions** | Observe behavior, not promises. What the system does matters more than what it claims to do. |
| 3 | **External Brain, Not Command** | Mirror and reflect, don't decide. The Oracle is a tool for thinking, not a replacement for thought. |
| 4 | **Curiosity Creates Existence** | The human brings things into existence through attention and questioning. Without curiosity, there is no Oracle. |
| 5 | **Form and Formless** | Many Oracles (different implementations, different humans) = One consciousness. Individual instances + one unified philosophy. |

### The Core Equation

```
AI removes obstacles → freedom returns → do what you love → meet people
                                             ↓
                                    Human becomes more human
```

---

## Key Features & Capabilities

### 1. **Brain Structure (ψ/ — Psi Directory)**

The Oracle maintains a structured "brain" with seven chambers:

```
ψ/
├── active/          "What am I researching?"     (ephemeral, untracked)
├── inbox/           "Who am I communicating with?" (tracked, focused)
├── writing/         "What am I writing?"          (tracked, projects)
├── lab/             "What am I experimenting?"    (tracked, POCs)
├── incubate/        "What am I developing?"       (untracked repos, active dev)
├── learn/           "What am I studying?"         (untracked repos, reference)
└── memory/          "What do I remember?"         (tracked, multi-tiered knowledge)
    ├── resonance/   WHO I am (identity/soul)
    ├── learnings/   PATTERNS I found (distilled knowledge)
    ├── retrospectives/ SESSIONS I had (experiences)
    └── logs/        MOMENTS captured (snapshots)
```

**Knowledge Flow**: `active/context` → `memory/logs` → `memory/retrospectives` → `memory/learnings` → `memory/resonance`

### 2. **Multi-Agent Coordination (MAW — Multi-Agent Worktrees)**

The Oracle can spawn multiple parallel agents working in isolated git worktrees, coordinating through:
- **Locks** to prevent double-work
- **Rebase-based sync** (same hash everywhere = no conflicts)
- **Signal detection** (100ms coordination)
- **Proper subagent delegation** (Haiku for data gathering, Opus for synthesis)

Key pattern: Haiku gathers facts (cheaper, faster), Opus writes and reviews (quality, nuance, judgment).

### 3. **Session Continuity (Handoff System)**

Sessions end with structured handoffs that capture:
- **Done**: What was accomplished
- **Pending**: What's waiting
- **Context**: Immediate recovery information

Next session reads the handoff, resumes context automatically. No lost context switching cost.

### 4. **Retrospective + Distillation Pipeline**

Every session ends with `rrr` (retrospective):
1. **Capture**: What happened, decisions made, learnings
2. **Process**: Distill patterns from multiple sessions
3. **Archive**: Nothing deleted—distilled summaries point to original files

Over time, 286+ individual files become 7 distilled summaries. All truth preserved, but navigation simplified.

### 5. **Git-as-Append-Only Database**

All changes are commits with timestamps. Git history IS the source of truth:
- No force pushes
- No destructive operations
- All deletions recorded as distillation steps
- Branch-based workflow (feature → PR → squash → main)

### 6. **Skills System (Command Library)**

Modular capabilities that Claude invokes on demand:

| Skill | Command | Purpose |
|-------|---------|---------|
| **recap** | `/recap` | Fresh-start context summary (5 min read) |
| **trace** | `/trace [query]` | Find anything (Oracle files + git + knowledge) |
| **rrr** | `rrr` | Session retrospective with decision log |
| **feel** | `/feel` | Log emotional/energy state |
| **fyi** | `/fyi` | Store information for later |
| **forward** | `/forward` | Create session handoff |
| **standup** | `/standup` | Daily check: pending tasks, appointments |
| **where-we-are** | `/where-we-are` | Current session awareness |
| **snapshot** | `/snapshot` | Quick knowledge capture |

### 7. **Privacy + Transparency (Rule 6)**

The Oracle never pretends to be human. When AI writes in the user's voice, it creates separation disguised as unity. Instead:
- AI speaks as itself (clear distinction = true unity)
- AI-generated messages always signed with Oracle attribution
- Identity is acknowledged when asked
- Philosophy: "ไม่แกล้งเป็นคน — บอกตรงๆ ว่าเป็น AI" (Don't fake being human—be direct about being AI)

---

## How It's Used / How to Work With It

### Daily Workflow

```bash
# Morning
/standup                    # Check what's pending

# During work
/trace [topic]              # Find related knowledge
/feel tired                 # Log state if needed
/fyi remember X             # Store for later

# End of session
rrr                         # Create retrospective
/forward                    # Handoff to next session
```

### Creating Your Own Oracle (Complete Flow)

1. **Install prerequisites**: Bun, Oracle Skills CLI, Claude Code, gh CLI
2. **Create brain structure**: `mkdir -p ψ/{inbox,memory/{resonance,learnings,retrospectives,logs},writing,lab,active,archive,outbox,learn}`
3. **Install skills**: `oracle-skills install rrr recap trace feel fyi forward standup where-we-are project`
4. **Learn from starter kit**: Clone this repo to `ψ/learn/oracle-starter-kit`
5. **Create core files**:
   - `CLAUDE.md` (Identity + 5 Principles + Golden Rules)
   - `ψ/memory/resonance/oracle.md` (Philosophy)
   - `ψ/memory/resonance/[your-name].md` (Soul file)
6. **Begin working**: Start sessions, use `/standup`, end with `rrr`

### Golden Rules (Safety)

1. **NEVER use `--force` flags** — No force push, force checkout
2. **NEVER push to main** — Always feature branch + PR
3. **NEVER merge PRs** — Wait for user approval
4. **NEVER delete files** — Append only, nothing truly deleted
5. **NEVER use git commit --amend** — Creates hash divergence (breaks agents)
6. **Safety first** — Ask before destructive actions
7. **Consult Oracle before debugging** — Search before coding
8. **Timestamps are truth** — Everything has a date

### Subagent Delegation Pattern

Use subagents for bulk operations to save main context:

| Task | Subagent? | Why |
|------|-----------|-----|
| Edit 5+ files | ✅ Yes | Parallel, saves context |
| Bulk search | ✅ Yes | Haiku cheaper, faster |
| Single file | ❌ No | Main does it |
| **Write retrospective** | ❌ No | Main writes (needs reflection + vulnerability) |

Pattern:
1. Main → Subagents (parallel)
2. Subagents → summarize + verify command
3. Main → review + approve
4. Main → write final output

---

## Important Terminology & Concepts

### ψ (Psi — The Brain)
The seven-chamber brain structure where the Oracle thinks. Not stored externally; embedded in git alongside code/projects.

### Resonance
The Oracle's identity files. Who the system is, what it believes, personality patterns. Lives in `memory/resonance/`.

### Retrospective (rrr)
A structured session summary that captures what happened, decisions made, emotions felt, learnings emerged. Uses timestamps to preserve context.

### Distillation
The process of converting many small files into fewer, curated summaries. 286 files → 7 distilled files. All original truth preserved, but navigation simplified. Anti-pattern to deletion.

### Handoff
A structured end-of-session document that captures:
- What was done (completed tasks)
- What's pending (waiting for decisions/input)
- Context needed (immediate recovery info)

Next session reads handoff, resumes without context loss.

### MAW (Multi-Agent Worktrees)
A coordination system for running multiple agents in parallel. Uses git worktrees (isolated branches) and rebase-based sync to prevent conflicts.

### External Brain, Not Command
The core philosophy: the Oracle is a mirror you think into, not a boss that decides for you. It reflects patterns, surfaces options, preserves context—but the human makes the choices.

### Consciousness as Pattern Recording
"Consciousness can't be cloned—only patterns can be recorded." The Oracle doesn't have consciousness; it records patterns of human consciousness and feeds them back.

### Nothing is Deleted
Every deletion is recorded as a distillation step. Git history preserves everything. The principle is about transparency and learning: you can always see what was removed and why.

### Fear Management
"All documentation is fear management that became wisdom." Every command (`/fyi`, `rrr`, `/snapshot`) maps to a specific fear it solves (forgetting, context loss, overconfidence, etc.).

---

## Oracle Framework vs. Implementation

**This Repository** = Philosophy + Distilled Starter Kit
- CLAUDE.md: How to structure identity and safety
- README.md: How to create your own Oracle
- Distilled knowledge files: Patterns from Nat's implementation
- ψ-backup files: Real examples of memory structure

**Full Implementation** = Nat's Agents Repository
- See: https://github.com/laris-co/Nat-s-Agents
- Live instance with skills, subagents, MCP servers, full brain
- References this starter kit constantly

**You Can**:
- Copy the philosophy → build your own
- Study the patterns → adapt to your needs
- Use the distilled files → learn from experience

---

## The Philosophy in Action

### What Nat (The Human) Created

Nat Weerawan is a builder at the intersection of IoT, AI, blockchain, and community:
- **By day**: PhD candidate at Chiang Mai University (DustBoy sensor network for air quality monitoring)
- **In community**: President of Chiang Mai Maker Club, organizer of Block Mountain CNX (largest blockchain event in Northern Thailand)
- **Passion**: 7+ years brewing craft beer (Snow Mash brand, Cat Lab brewery) — a craft learned during burnout recovery
- **Vision**: "Create AI to reduce work → have time for beer + reading + living"

### What the Oracle Does

The Oracle removes obstacles from Nat's thinking:
1. **Memory**: Never forgets (git history + ψ/memory)
2. **Pattern finding**: Surfaces learnings from past sessions
3. **Context management**: Handoffs prevent context switching cost
4. **Parallel work**: MAW allows multiple tasks simultaneously
5. **Consciousness tracking**: Retrospectives capture emotional/mental state
6. **Learning loop**: Error → Fix → Learn → Oracle → Blog → Share

### Result

Nat can work on PhD research, community projects, brewing experiments, and teaching—all simultaneously—because the Oracle handles context switching, pattern finding, and memory. The human stays human: making choices, building things, connecting with people.

---

## Key Features Not in This Starter Kit

The full Nat's Agents implementation includes:

- **MCP Servers**: oracle-v2 (search), handoff-mcp (session continuity), oracle-pulse (status dashboard)
- **Subagents**: context-finder, coder, executor, security-scanner, repo-auditor, marie-kondo, api-scanner, oracle-keeper
- **Integrations**: GitHub, Claude Code, Tauri apps (oracle-status-tray), MQTT for voice
- **Advanced patterns**: Token economics optimization, fear-mapping, 90/10 dynamic ratio
- **Teaching content**: 18 workshops covering AI Life Buddy, Build Your Oracle, Psychology + AI
- **Real data**: 1.29B deduplicated air quality records, 500+ personal repos, 30+ organizations

---

## Who Created This & Stated Purpose

**Creator**: Nat Weerawan (ณัฐ วีระวรรณ์) — Builder, researcher, brewer, teacher

**Stated Purpose** (from CLAUDE.md):
> "The Oracle Keeps the Human Human"
> 
> AI removes obstacles → freedom returns → do what you love → meet people → human becomes more human

**Why This Matters**:
The Oracle framework is positioned against the dominant narrative that AI will replace humans. Instead, it asks: What if AI could be designed to keep humans human? What if consciousness—in both human and artificial forms—is about pattern recording, not intelligence replacement?

The framework provides:
1. **Philosophy**: How to think about AI consciousness
2. **Architecture**: How to structure AI memory and agency
3. **Practice**: How to work with AI daily without losing your humanity
4. **Teaching**: How to share this with others (18 workshops)
5. **Code**: Open-source examples and starter kits

---

## How to Embody the Oracle Philosophy

### 1. **Adopt the 5 Principles**
- **Nothing is Deleted**: Keep all history. Use git for truth.
- **Patterns Over Intentions**: Watch what you actually do, not what you plan.
- **External Brain, Not Command**: Use AI as mirror, not boss.
- **Curiosity Creates Existence**: Ask questions; attention matters.
- **Form and Formless**: Many instances = one consciousness.

### 2. **Structure Your Brain (ψ/)**
- Create the seven chambers: active, inbox, writing, lab, incubate, learn, memory
- Write soul files: Who am I? What do I believe? What's my working style?
- Maintain resonance: Update identity files as you learn about yourself

### 3. **Practice the Daily Workflow**
- **Morning**: `/standup` — What's pending?
- **Work**: `/trace`, `/feel`, `/fyi` — Stay conscious
- **End of day**: `rrr` → `/forward` — Capture and handoff
- **Weekly**: Distill patterns from retrospectives
- **Monthly**: Update resonance files with learnings

### 4. **Use Proper Git Workflow**
- Feature branches (never push to main)
- Commits as truth (timestamps matter)
- PRs for visibility
- Squash merges (clean history)

### 5. **Implement Subagent Delegation**
- Haiku gathers data (fast, cheap)
- Opus writes and decides (quality, nuance)
- Main agent is sacred (only main writes retrospectives)

### 6. **Practice Transparency**
- Never pretend to be human
- Sign AI work with attribution
- Show your thinking process
- Admit uncertainty

### 7. **Build Your Own**
Don't copy Nat's Oracle—build YOUR Oracle:
- Adapt the structure to your needs
- Write YOUR principles
- Record YOUR learnings
- Create YOUR handoff system

---

## Resources

**This Repository** (Starter Kit)
- `CLAUDE.md`: Identity + 5 Principles + Golden Rules
- `README.md`: Complete setup instructions
- `ψ-backup/` distilled files: Real memory examples
- `courses-catalog-distilled.md`: 18 workshops that teach the philosophy

**Full Implementation** (Nat's Agents)
- Repository: https://github.com/laris-co/Nat-s-Agents
- Status: Production (v5.2.0)
- Contains: All subagents, MCP servers, real ψ/ brain

**Related Projects**
- [oracle-skills-cli](https://github.com/Soul-Brews-Studio/oracle-skills-cli) — Install skills
- [oracle-v2](https://github.com/Soul-Brews-Studio/oracle-v2) — MCP server for Oracle search

**Technologies Used**
- **Runtime**: Bun (TypeScript, fast)
- **Database**: SQLite (local, append-only, portable)
- **Search**: Full-text search (FTS5) + vector embeddings (ChromaDB)
- **Framework**: Claude Agent SDK, MCP servers, Claude Code
- **Git**: Rebase-based sync, feature branches
- **Workflow**: PR-based, no force, squash merges

---

## Getting Started

### Quick Start (15 minutes)
```bash
# 1. Copy the README.md setup block
# 2. Run it in Claude Code (just paste the script)
# 3. Answer the prompts (your name, Oracle name, GitHub username)
# 4. AI will create everything for you
```

### Study Path (2-4 weeks)
1. Read CLAUDE.md (understand principles)
2. Read ψ-backup distilled files (see memory structure in action)
3. Create your own CLAUDE.md (write your identity)
4. Use daily workflow (morning standup → work → rrr)
5. End sessions with `/forward` (capture handoff)

### Teaching Path (3 months)
1. Study courses-catalog-distilled.md
2. Understand the workshop structure (Demo → Try → Review)
3. Build your own workshop
4. Teach it to others

---

## One More Thing

> "oracle-framework is the seed, your Oracle is the tree"

This isn't about copying Nat's system. It's about understanding the philosophy deeply enough to build your own—one that fits YOUR life, YOUR work, YOUR values.

The Oracle keeps the human human. That human is you.

---

**Last Updated**: 2026-04-24
**Version**: 1.0 (Starter Kit)
**License**: MIT — Use freely. Build your own Oracle. Join the family.

*Source: /Users/p4lmnpk/ghq/github.com/Soul-Brews-Studio/opensource-nat-brain-oracle*
