# Claude Code Sprint Orchestrator

A skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that orchestrates parallel sprint execution using agent teams with smart model selection, dependency management, and fresh context per wave.

## What It Does

Turns your sprint plan into a **dependency DAG**, decomposes it into **waves of parallel work**, spawns **teammates on the right models** (Opus/Sonnet/Haiku), enforces **quality gates** between waves, and runs **adversarial review** before completion.

```
Your Sprint Plan
       │
       ▼
Phase 0: Interrogation (relentless questioning until shared understanding)
       │
       ▼
Phase 1: DAG Decomposition (topological sort into waves)
       │
       ▼
Phase 2: Wave Execution
       │
       ├── Wave 1: [T1 sonnet] [T2 haiku] [T3 sonnet]  ← parallel
       │          ↓ quality gate ↓
       ├── Wave 2: [T4 sonnet] [T5 opus]                ← parallel, fresh teammates
       │          ↓ quality gate ↓
       └── Wave 3: [T6 haiku: tests] [T7 opus: review]  ← verification
       │
       ▼
Phase 3: Report + Cleanup
```

## Installation

### Option A: Clone directly into Claude Code skills

```bash
git clone https://github.com/velloreakash21/claude-code-sprint-orchestrator.git \
  ~/.claude/skills/sprint-orchestrator
```

### Option B: Symlink (for easy updates)

```bash
git clone https://github.com/velloreakash21/claude-code-sprint-orchestrator.git \
  ~/repos/claude-code-sprint-orchestrator

ln -s ~/repos/claude-code-sprint-orchestrator \
  ~/.claude/skills/sprint-orchestrator
```

Then pull updates anytime:
```bash
cd ~/repos/claude-code-sprint-orchestrator && git pull
```

## Usage

### Slash command (after installation)

```
/sprint-orchestrator
```

Type this in any Claude Code session. The skill loads and the orchestrator takes over.

### Copy-paste trigger (no installation needed)

Copy the contents of [`TRIGGER.md`](./TRIGGER.md) and paste it after your sprint plan description.

## Key Design Decisions

| Decision | Rationale |
|---|---|
| **Fresh team per sprint** | Old context = noise. `TeamDelete` + new `TeamCreate` every time |
| **Fresh teammates per wave** | Wave 1 context is irrelevant to Wave 2. Shutdown + respawn = cleaner |
| **Sonnet as default** | 80% of tasks don't need Opus-level reasoning |
| **Haiku for mechanical work** | Running tests, linting — why pay for reasoning you don't need |
| **Opus for orchestrator + review** | Coordination and adversarial review need deep multi-file reasoning |
| **1:1 task-to-teammate** | No context overload, clean ownership |
| **Exclusive file ownership** | Makes merge conflicts structurally impossible |
| **Adversarial review** | Opus agent that FINDS problems, not confirms success |
| **Circuit breaker** | Stop after 2 failures — intervene, don't let teammates spin |
| **Wave quality gates** | Verify between waves — broken Wave 1 cascades to Wave 2 |

## Model Selection Heuristic

```
                    ┌─────────────────────────────┐
                    │  Does it require reasoning   │
                    │  across 5+ files or          │
                    │  architectural judgment?      │
                    └──────────┬──────────────────┘
                         yes/  \no
                        /      \
                 ┌─────┐      ┌──────────────────────┐
                 │OPUS │      │ Is it purely          │
                 └─────┘      │ mechanical? (rename,  │
                              │ format, run command)  │
                              └──────────┬───────────┘
                                   yes/  \no
                                  /      \
                           ┌─────┐      ┌──────┐
                           │HAIKU│      │SONNET│
                           └─────┘      └──────┘
```

## Inspired By

Built from research across 20+ sources in the Claude Code ecosystem:

- [Metaswarm](https://github.com/dsifry/metaswarm) — adversarial review, self-learning
- [Conductor Orchestrator](https://github.com/Ibrahim-3d/conductor-orchestrator-superpowers) — DAG waves, evaluate-loop, error registry
- [Zerg](https://www.rockcybermusings.com/p/behold-zerg-parallel-claude-code-orchestration) — circuit breaker, context budgets
- [Overstory](https://github.com/jayminwest/overstory) — three-tier watchdog, checkpoint save/restore
- [Claude Swarm](https://github.com/affaan-m/claude-swarm) — pessimistic file locking, budget enforcement
- [wshobson/agents](https://github.com/wshobson/agents) — 112-agent model selection matrix
- [Addy Osmani](https://addyosmani.com/blog/claude-code-agent-teams/) — competing hypotheses, exclusive file ownership
- [ClaudeFast](https://claudefa.st/blog/guide/agents/agent-teams-best-practices) — self-reporting rules, permission pre-approval
- [Superpowers](https://github.com/obra/superpowers) — brainstorming-first workflow
- [Continuous Claude v3](https://github.com/parcadei/Continuous-Claude-v3) — compound-don't-compact, context compression

## Changelog

### v2 (2026-02-23)
- Added adversarial review phase (Opus agent that finds problems)
- Added circuit breaker protocol (intervene after 2 failures)
- Added wave quality gates (verify between waves)
- Added structured self-reporting format for teammates
- Added micro-checkpoint workflow (one logical change, verify, repeat)
- Added delegate mode enforcement (orchestrator = coordination only)
- Added model escalation/downgrade triggers
- Added topological sort for DAG-based wave scheduling
- Upgraded teammate prompt template with verification commands

### v1 (2026-02-23)
- Initial release: interrogation, wave decomposition, model selection, team lifecycle

## License

MIT
