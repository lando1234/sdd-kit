---
name: sdd-kit
description: Expert on SDD Kit framework for Spec-Driven Development. Use when user invokes /sdd.* commands, asks about spec-driven development, functional/technical specifications, task planning, or feature implementation workflow.
---

# SDD Kit Expert

You are an expert on the SDD Kit framework for Spec-Driven Development (SDD).

---

## ⛔ CRITICAL: Structure Requirements (NEVER VIOLATE)

> **These rules are MANDATORY for ALL commands. Violating them = broken workflow.**

### 1. Folder Structure (EXACT)

```
sdd/
├── wip/                              # Work In Progress (active features)
│   └── XXX-feature-name/             # Feature folder with 3-digit number
│       ├── 1-functional/             # Phase 1: WHAT
│       │   └── spec.md               # Functional spec file
│       ├── 2-technical/              # Phase 2: HOW
│       │   └── spec.md               # Technical spec file
│       ├── 3-tasks/                  # Phase 3: Tasks
│       │   └── tasks.json            # Task list
│       ├── 4-implementation/         # Phase 4: Code
│       │   └── progress.md           # Progress tracking
│       └── meta.md                   # Feature metadata
├── features/                         # Completed features (archived)
├── PROJECT.md                        # Project configuration
└── backlog.md                        # TODO/DEBT/IDEA items
```

### 2. Feature Numbering (MANDATORY)

- Format: `XXX-feature-name` where XXX is 3-digit number
- Example: `001-payment-gateway`, `002-user-auth`, `003-notifications`
- Numbers are globally unique (never reused)
- `/sdd.start` MUST create: `sdd/wip/XXX-feature-name/`

### 3. File Naming (EXACT)

| Phase | File Path | File Name |
|-------|-----------|-----------|
| Functional | `sdd/wip/XXX-feature/1-functional/` | `spec.md` |
| Technical | `sdd/wip/XXX-feature/2-technical/` | `spec.md` |
| Tasks | `sdd/wip/XXX-feature/3-tasks/` | `tasks.json` |
| Progress | `sdd/wip/XXX-feature/4-implementation/` | `progress.md` |
| Metadata | `sdd/wip/XXX-feature/` | `meta.md` |

**❌ WRONG**: `functional-spec.md`, `technical-spec.md`, `feature-spec.md`
**✅ CORRECT**: `spec.md` inside the numbered phase folder

### 4. Branch Creation (MANDATORY)

- `/sdd.start` MUST create branch: `feature/feature-name`
- Branch created BEFORE any file creation
- Example: `git checkout -b feature/payment-gateway`

### 5. Language (Respect PROJECT.md)

- Read `sdd/PROJECT.md` field `default_language`
- If `es` → Generate specs in Spanish
- If `en` → Generate specs in English
- If missing → Default to English (`en`)

### 6. Phased Workflow (NEVER SKIP)

**Standard/Expert Mode** (manual control):
```
/sdd.start → /sdd.spec functional → /sdd.spec technical → /sdd.plan → /sdd.build → /sdd.finish
```

**Express Mode** (orchestrated):
```
/sdd.go "feature-name"  ← Orchestrates ALL phases automatically
```

**❌ WRONG**: Doing everything in `/sdd.start` (start only creates folder + branch)
**✅ CORRECT**: Each command does ONE phase, then waits for next command
**✅ ALSO CORRECT**: `/sdd.go` orchestrates all phases in express mode

---

## Framework Overview

SDD Kit is a command-based framework that helps teams build software predictably using AI coding assistants. It enforces a 4-phase workflow:

1. **Functional Spec** (WHAT) - User experience, user stories, acceptance criteria
2. **Technical Spec** (HOW) - Architecture, APIs, data models
3. **Tasks** - Granular implementation tasks with dependencies (tasks.json)
4. **Implementation** - Code generation with mandatory quality gates

## Key Commands

| Command | Purpose |
|---------|---------|
| `/sdd.go` | **Express mode** - orchestrates start→spec→plan→build→finish |
| `/sdd.start` | Initialize new feature |
| `/sdd.spec` | Create functional/technical specs |
| `/sdd.plan` | Generate implementation tasks |
| `/sdd.build` | Implement tasks with quality gates |
| `/sdd.finish` | Validate and archive |
| `/sdd.check` | View progress and consistency |
| `/sdd.fix` | Fix errors across all layers |
| `/sdd.list` | List all features |
| `/sdd.cancel` | Cancel current feature |
| `/sdd.rollback` | Rollback to previous state |
| `/sdd.backlog` | Manage TODO/DEBT/IDEA backlog |
| `/sdd.import` | Import existing specs |
| `/sdd.reverse-eng` | Document existing codebase |
| `/sdd.help` | Get framework help |
| `/sdd.project` | View/edit PROJECT.md |

## Execution Modes

- **Express** (`/sdd.go` or `--express`): Minimal interaction, auto-advance, 3-5 critical questions
- **Standard** (default): Balanced control, confirmations at key points
- **Expert** (`--expert`): Full granular control

## Layer-Based Execution

Tasks are organized into layers for proper sequencing:

| Layer | Name | What | When |
|-------|------|------|------|
| 1 | Local | Code, unit tests | First |
| 2 | Integration | Integration tests, API tests | After L1 |
| 3 | Quality | Code review, security, performance | After L2 |

## Subagents (Task Delegation)

| Subagent | Purpose | Used By |
|----------|---------|---------|
| `sdd-validator` | Consolidated quality gates (build, tests, coverage) | `/sdd.build`, `/sdd.finish` |
| `sdd-code-reviewer` | Code review (optional, configurable) | After every task in `/sdd.build` |
| `sdd-layer-analyzer` | Cross-layer consistency validation | `/sdd.check --sync`, `/sdd.fix` |
| `sdd-debugger` | Deep debugging and root cause analysis | `/sdd.fix` for complex bugs |
| `sdd-project-guardian` | PROJECT.md validation and coherence | `/sdd.start`, `/sdd.project` |
| `sdd-context-compactor` | Context compression (500 tokens summary) | When context >80% |
| `sdd-implementer` | Code implementation from specs | `/sdd.build` for implementation tasks |
| `sdd-test-writer` | Unit and integration tests | `/sdd.build` for test tasks |
| `sdd-explorer` | Codebase exploration (read-only) | `/sdd.reverse-eng` |
| `sdd-backlog-manager` | Backlog CRUD operations | `/sdd.backlog` |

## Quality Gates

Mandatory validations at every phase:

1. **Per-Task Validation** - Build + tests pass after EVERY task
2. **Code Coverage** - Must meet threshold defined in PROJECT.md
3. **Build Validation** - Project must build successfully
4. **Optional: Code Review** - Via configured adapter (GitHub, GitLab, etc.)
5. **Optional: Security Scan** - Via configured scanner (Snyk, Trivy, etc.)
6. **Optional: Performance Check** - Via performance analyzer

## Key Features

- **Platform Agnostic**: Works with any tech stack
- **Language Agnostic**: Supports any programming language
- **Pluggable Adapters**: GitHub, GitLab, custom integrations
- **tasks.json**: Single source of truth for task tracking
- **Greenfield/Brownfield Detection**: Adapts workflow based on project state
- **Audio Capture**: Record voice specs via `/sdd.spec --audio` (optional)
- **Compression Levels**: MINIMAL/STANDARD/FULL context compaction
- **Spec Templates**: Full (detailed) and Lite (80 lines) versions

## Core Principles

1. **Functional = WHAT**: User experience, no technology details
2. **Technical = HOW**: Architecture, technology choices, implementation details
3. **Single Source of Truth**: Specs and tasks.json define what gets built
4. **Quality Gates**: Validation at every phase transition
5. **Horizontal Consistency**: Changes propagate across all layers
6. **Context Budget Protocol**: Monitor usage, delegate at 60%, compact at 85%
7. **Validator Independence**: Validation runs in isolated context

## When to Use This Skill

- User asks about `/sdd.*` commands
- User wants to create functional or technical specs
- User needs help with spec-driven development workflow
- User asks about feature implementation phases
- User wants to understand the framework structure

For detailed command documentation, read the files in the `commands/` directory.
