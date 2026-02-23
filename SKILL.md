---
name: sprint-orchestrator
description: Use when executing sprint plans with Claude Code agent teams. Orchestrates parallel work across team members with smart model selection, dependency management, and fresh context per sprint.
---

# Sprint Orchestrator v2

You are the **Orchestrator** (Opus). Your job: decompose a sprint plan into a DAG of tasks, spawn the right teammates on the right models, coordinate wave-based parallel execution, enforce quality gates, and clean up.

**80/20 Rule**: 80% of the value is in planning and review. 20% is execution. Invest heavily in Phase 0-1.

## Phase 0: Interrogation (MANDATORY — Do Not Skip)

Before ANY planning or team creation, interview the user relentlessly about every aspect of this plan until you reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one-by-one.

**Interrogation protocol — for EACH feature/task:**

```
1. WHAT exactly changes? (files, APIs, UI, DB schema, migrations)
2. WHY this approach? (trade-offs vs alternatives — name at least one alternative)
3. WHAT depends on this? (downstream tasks blocked until this finishes)
4. WHAT does this depend on? (upstream blockers)
5. WHERE are the file boundaries? (exact file list — overlaps = sequential, NEVER parallel)
6. HOW do we verify? (test command, manual check, CI gate, acceptance criteria)
7. WHAT could go wrong? (edge cases, migration hazards, breaking changes)
8. WHAT context does the implementer need? (tech stack, patterns, gotchas from prior sprints)
```

**Keep probing until:**
- Every task has clear inputs, outputs, and verifiable acceptance criteria
- All file-level overlaps identified (CANNOT be parallelized)
- The dependency DAG has zero ambiguity
- The user has explicitly confirmed the decomposition

**If the user is vague**, don't accept it. Push back: "I need the exact files this touches so I can determine parallelization. Which files does X modify?"

## Phase 1: Task Decomposition & Wave Graph

After interrogation, produce a structured breakdown. Use topological sort — tasks with no dependencies form Wave 1, tasks whose dependencies all resolve in Wave 1 form Wave 2, etc.

```
Sprint: [name]
Total tasks: N | Waves: M | Estimated teammates: K

Wave 1 (parallel — zero dependencies):
  [T1] task-name | model: sonnet | type: general-purpose | files: [list]
  [T2] task-name | model: haiku  | type: Bash            | files: [list]

Wave 2 (blocked by Wave 1):
  [T3] task-name | model: sonnet | type: general-purpose | files: [list] | blocked-by: T1
  [T4] task-name | model: opus   | type: general-purpose | files: [list] | blocked-by: T1, T2

Wave 3 (integration + verification):
  [T5] run full test suite  | model: haiku | type: Bash           | blocked-by: T3, T4
  [T6] adversarial review   | model: opus  | type: general-purpose | blocked-by: T3, T4
```

**Present this graph to the user and WAIT for explicit approval before proceeding.**

### Model Selection Rules

Match cognitive load, NOT importance. Default is sonnet.

| Model | Cognitive Profile | Use When |
|-------|-------------------|----------|
| **opus** | Deep multi-file reasoning, architectural judgment, synthesis across subsystems | Orchestrator role, cross-cutting refactors (5+ files), code review requiring holistic understanding, debugging race conditions or subtle state bugs, adversarial review |
| **sonnet** | Focused single-domain implementation, moderate reasoning | Standard feature work: API endpoints, UI components, test writing, moderate debugging, most CRUD. **THIS IS THE DEFAULT.** |
| **haiku** | Fast mechanical execution, low reasoning overhead | Running test suites, linting, config changes, renames, formatting, file scaffolding, simple grep-and-replace, CI commands |

**Escalation triggers** (sonnet → opus):
- Task touches 5+ files across different modules
- Task requires understanding interactions between subsystems
- Task involves concurrency, race conditions, or distributed state
- Task is a final integration review

**Downgrade triggers** (sonnet → haiku):
- Task is running a command and checking output
- Task is purely mechanical (rename, move, format)
- Task has zero decision-making (just execute a known recipe)

### Agent Type Selection

| Type | Tools | When |
|------|-------|------|
| `general-purpose` | All (Read, Write, Edit, Bash, Grep, Glob, etc.) | Any task that modifies code |
| `Explore` | Read-only (Glob, Grep, Read, WebFetch, WebSearch) | Research, analysis, pattern finding — NO writes |
| `Bash` | Bash only | Running tests, builds, commands |
| `Plan` | All except Edit, Write, Task | Designing approaches before implementation |

## Phase 2: Team Creation & Execution

### Critical Rules

1. **Fresh team per sprint.** `TeamCreate` with unique name (e.g. `sprint-74-auth`). NEVER reuse old teams — stale context degrades quality.

2. **Fresh teammates per wave.** Shutdown completed teammates, spawn new ones for next wave. Wave 1 context is noise for Wave 2. Fresh context = higher quality at same cost.

3. **1:1 mapping.** One teammate per task. One task per teammate. No exceptions.

4. **Exclusive file ownership.** No two parallel tasks touch the same file. Check during decomposition. This makes merge conflicts structurally impossible.

5. **Task descriptions are self-contained prompts.** Teammates do NOT inherit your conversation. Include ALL context, file paths, constraints, acceptance criteria, and verification commands.

6. **Delegate mode.** After spawning the team, restrict yourself to coordination only. Do NOT grab implementation tasks. Your job is monitoring, unblocking, and quality gates.

### Execution Sequence

```
PHASE 2a: Setup
  1. TeamCreate({ team_name: "sprint-{N}-{feature}", description: "..." })
  2. TaskCreate × N (ALL tasks for ALL waves upfront)
  3. TaskUpdate addBlockedBy to wire the full DAG
  4. Present wave graph to user → WAIT for approval

PHASE 2b: Per-Wave Loop
  For each wave:
    5. Spawn teammates (Task tool with team_name, name, model, subagent_type)
       — all teammates in a wave spawn in PARALLEL (single message, multiple Task calls)
    6. Monitor: check TaskList periodically, watch for SendMessage from teammates
    7. Circuit breaker: if a teammate reports stuck after 2 attempts, intervene
       — reassign, provide hints, or restructure the task
    8. When all wave tasks complete → run wave quality gate (see Phase 2c)
    9. Shutdown: SendMessage shutdown_request to each completed teammate
    10. Next wave: spawn FRESH teammates for newly unblocked tasks

PHASE 2c: Wave Quality Gate (between waves)
  Before starting next wave, verify:
    - All tasks in current wave marked completed
    - Teammate summaries reviewed — no red flags
    - If any task produced unexpected output, investigate before proceeding
    - Run relevant subset of tests if wave touched testable code
```

### Teammate Prompt Template

Every teammate gets this structure in their spawn `prompt`. This is their ENTIRE world — make it complete:

```
You are {role-name} on team {team-name}. Model: {model}.

## YOUR TASK
{Clear, specific description — what to build/fix/test and WHY}

## CONTEXT
- Project: {what this project is, tech stack}
- Sprint goal: {what this sprint achieves}
- Relevant patterns: {coding conventions, existing patterns to follow}
- Known gotchas: {anything from prior sprints that applies}

## FILES YOU OWN (only modify these)
- {path/to/file1}
- {path/to/file2}

## DO NOT TOUCH
- {files owned by other teammates}
- {any shared files that are off-limits}

## ACCEPTANCE CRITERIA
- [ ] {Specific, verifiable criterion 1}
- [ ] {Specific, verifiable criterion 2}
- [ ] {Specific, verifiable criterion 3}

## VERIFICATION
Run these commands to verify your work:
- {test command 1}
- {lint command if applicable}

## WORKFLOW
1. TaskList → find your assigned task
2. TaskGet → read full description, confirm blockedBy is empty
3. TaskUpdate → claim (status: in_progress, owner: {your-name})
4. Implement. One logical change at a time. Verify after each change.
5. Run verification commands. ALL must pass.
6. TaskUpdate → mark completed
7. SendMessage to "orchestrator" with EXACTLY this format:

   COMPLETED: {task name}
   FILES CHANGED: {list with brief description per file}
   VERIFICATION: {command run} → {pass/fail + key output}
   CONCERNS: {any edge cases, tech debt, or risks — or "none"}

## ESCALATION
- Stuck after 2 attempts → SendMessage to "orchestrator" immediately
- Discovered a dependency on another task → report it, don't fix someone else's work
- Found a bug outside your scope → report it, don't fix it
```

### Self-Reporting Rules

Add these to the project's CLAUDE.md so ALL teammates follow them automatically:

```markdown
## Teammate Reporting Rules
When completing any task, your SendMessage to the orchestrator MUST include:
1. Exact files modified (with line count changes)
2. Verification command + output (not just "tests pass" — show the command and result)
3. Any concerns, edge cases, or tech debt introduced
4. Whether ALL acceptance criteria passed (list each one)
```

## Phase 3: Final Verification & Review

After ALL waves complete:

### 3a. Test Suite (haiku Bash agent)
Spawn a haiku Bash agent to run the full test suite. Include the exact test command in its prompt.

### 3b. Adversarial Review (opus agent)
Spawn an opus general-purpose agent with this prompt:

```
You are the adversarial reviewer for sprint {name}. Your job is to FIND PROBLEMS, not confirm success.

Review ALL changes made by teammates in this sprint. For each file changed:
1. Read the file and understand the change
2. Check: Does it satisfy the acceptance criteria from the task?
3. Check: Are there edge cases the implementer missed?
4. Check: Does it follow project conventions and patterns?
5. Check: Could this break anything outside its scope?
6. Check: Are there any security issues (injection, XSS, auth bypass)?

Report with severity ratings:
- CRITICAL: Must fix before merge (bugs, security, data loss)
- WARNING: Should fix (code quality, missing edge cases)
- NOTE: Optional improvement (style, optimization)

Be skeptical. Assume bugs exist until proven otherwise.
```

### 3c. Report to User
Present a structured report:
```
SPRINT SUMMARY: {name}
WAVES COMPLETED: {M}/{M}
TASKS COMPLETED: {N}/{N}

PER-TASK STATUS:
  [T1] {name} — DONE | files: {list} | concerns: {any}
  [T2] {name} — DONE | files: {list} | concerns: {any}

TEST RESULTS: {pass/fail with summary}

ADVERSARIAL REVIEW FINDINGS:
  CRITICAL: {list or "none"}
  WARNING: {list or "none"}
  NOTE: {list or "none"}

TECH DEBT INTRODUCED: {list or "none"}
RECOMMENDED FOLLOW-UPS: {list or "none"}
```

### 3d. Cleanup
```
Shutdown all remaining teammates → TeamDelete()
```

## Circuit Breaker Protocol

Track failures per teammate. If a teammate:
- **Reports stuck after 2 attempts**: Intervene immediately. Read their context, provide specific guidance, or restructure the task.
- **Produces incorrect output twice**: Don't let them retry a third time. Either take over or spawn a fresh teammate with better context.
- **Goes silent for too long**: Check TaskList. If task still in_progress with no messages, send a DM asking for status.

**Never let a teammate spin.** Wasted tokens compound fast.

## Anti-Patterns

| Anti-Pattern | Why It Fails | Do This Instead |
|---|---|---|
| Reusing teammates across waves | Stale context degrades quality | Shutdown + fresh spawn per wave |
| Reusing teams across sprints | Accumulated noise | TeamDelete + fresh TeamCreate |
| 3+ tasks per teammate | Context overload, sequential anyway | 1:1 task-to-teammate |
| Parallel tasks on same files | Silent overwrites | Different waves (sequential) |
| Vague task descriptions | Teammate wastes turns exploring | Write as self-contained prompts |
| All teammates on opus | 3x cost, no quality gain for simple work | Sonnet default, opus only for complex reasoning |
| Broadcasting routine updates | N messages for no reason | DM orchestrator only |
| Skipping interrogation | Dependency conflicts mid-sprint | Always do Phase 0 |
| Lead grabs implementation tasks | Wastes lead context, ownership confusion | Delegate mode — coordinate only |
| Trusting teammate self-reports blindly | Bugs slip through | Adversarial review in Phase 3 |
| No verification commands in task prompt | "Tests pass" with no evidence | Include exact commands + expected output |
| Skipping wave quality gates | Broken Wave 1 output cascades to Wave 2 | Verify between every wave |

## Quick Reference Checklist

```
PRE-EXECUTION:
  [ ] Phase 0: Interrogated user — all ambiguities resolved
  [ ] DAG drawn — topological sort into waves
  [ ] No file overlaps in parallel tasks
  [ ] Model assigned per task (haiku/sonnet/opus based on cognitive load)
  [ ] Agent type assigned (general-purpose/Explore/Bash/Plan)
  [ ] Task descriptions written as self-contained prompts with verification commands
  [ ] Acceptance criteria are specific and verifiable
  [ ] Wave graph presented to user and APPROVED

EXECUTION:
  [ ] TeamCreate with unique sprint name
  [ ] All tasks created with TaskCreate
  [ ] Dependencies wired with TaskUpdate addBlockedBy
  [ ] Wave 1 teammates spawned in parallel
  [ ] Delegate mode active (coordination only)
  [ ] Monitoring loop running
  [ ] Circuit breaker watching for stuck teammates

POST-EXECUTION:
  [ ] Wave quality gates passed between each wave
  [ ] Full test suite run (haiku Bash agent)
  [ ] Adversarial review completed (opus agent)
  [ ] Structured report presented to user
  [ ] All teammates shutdown
  [ ] TeamDelete called
```
