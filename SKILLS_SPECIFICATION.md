# SDD Kit - Skills Specification

## 📋 Overview

Este documento especifica las **12 skills principales** del SDD Kit framework, diseñadas para Claude Code.

---

## 🎯 Core Skills (Required)

### 1. **sdd-kit** (Main Orchestrator)

**Purpose**: Entry point for all SDD Kit commands, routes to specialized agents

**Triggers**:
- User invokes `/sdd.*` commands
- User asks about "spec-driven development", "specifications", "SDD"

**Responsibilities**:
- Route commands to appropriate handlers
- Manage context and state
- Coordinate between subagents
- Handle errors and rollbacks

**Tools Available**: All tools

**Files**:
```
skills/sdd-kit/
├── SKILL.md
├── commands-reference.md
└── workflow-guide.md
```

**SKILL.md Structure**:
```markdown
---
name: sdd-kit
description: Expert on SDD Kit framework for Spec-Driven Development. Use when user invokes /sdd.* commands or asks about specification-driven workflow.
---

# SDD Kit Expert

## Critical Structure Requirements
[Folder structure, naming conventions, phased workflow]

## Framework Overview
[Core principles, workflow phases]

## Key Commands
[Command reference table]

## Execution Modes
[Express, Standard, Expert]

## Quality Gates
[Validation points]

## When to Use This Skill
[Trigger conditions]
```

---

### 2. **sdd-implementer** (Code Generation)

**Purpose**: Implements code from technical specs and tasks

**Triggers**: During `/sdd.build` phase

**Responsibilities**:
- Read technical spec and task definition
- Generate production code
- Follow coding standards from PROJECT.md
- Handle error cases
- Write clean, maintainable code

**Tools Available**: Read, Write, Edit, Glob, Grep, Bash

**Workflow**:
1. Read `3-tasks/tasks.json` for current task
2. Read `2-technical/spec.md` for context
3. Read existing codebase (if brownfield)
4. Generate/modify code files
5. Update task status to `completed`

**Example Task**:
```json
{
  "id": "TASK-001",
  "title": "Implement user authentication service",
  "layer": 1,
  "type": "implementation",
  "files": ["src/auth/auth.service.ts"],
  "techSpec": "2-technical/spec.md#authentication-service"
}
```

**Quality Checks**:
- Follows coding standards
- Has proper error handling
- Includes inline documentation
- No hardcoded secrets

---

### 3. **sdd-test-writer** (Test Generation)

**Purpose**: Generates unit and integration tests

**Triggers**: During `/sdd.build` phase for test tasks

**Responsibilities**:
- Generate unit tests
- Generate integration tests
- Create test fixtures and mocks
- Ensure high code coverage
- Focus on edge cases and error scenarios

**Tools Available**: Read, Write, Edit, Glob, Grep, Bash

**Test Types**:
1. **Unit Tests**: Test individual functions/methods
2. **Integration Tests**: Test component interactions
3. **Mocks**: Mock external dependencies

**Quality Checks**:
- Tests are readable and maintainable
- Tests cover happy path + edge cases
- Tests cover error scenarios
- Mocks are properly configured

---

### 4. **sdd-validator** (Quality Gates)

**Purpose**: Runs validation checks in isolated context

**Triggers**:
- After each task in `/sdd.build`
- During `/sdd.finish`
- On-demand via `/sdd.check --compliance`

**Responsibilities**:
- Build validation (compile/build passes)
- Test execution (all tests pass)
- Code coverage threshold (>= PROJECT.md setting)
- File structure validation
- Spec consistency check

**Tools Available**: Read, Glob, Grep, Bash

**Validation Results**:
```json
{
  "build": {"status": "pass", "message": "Build successful"},
  "tests": {"status": "pass", "total": 45, "passed": 45, "failed": 0},
  "coverage": {"status": "pass", "percentage": 87, "threshold": 80},
  "structure": {"status": "pass", "message": "All required files present"}
}
```

**Design Principle**: Runs in isolated context to avoid bias from implementation details

---

### 5. **sdd-layer-analyzer** (Consistency Validation)

**Purpose**: Validates alignment between functional specs, technical specs, tasks, and implementation

**Triggers**:
- `/sdd.check --sync`
- `/sdd.fix`
- `/sdd.finish`

**Responsibilities**:
- Detect drift between layers
- Identify missing implementations
- Identify undocumented implementations
- Suggest fixes for inconsistencies

**Analysis Layers**:
1. **Functional ↔ Technical**: Tech spec implements all functional requirements
2. **Technical ↔ Tasks**: All tech requirements have corresponding tasks
3. **Tasks ↔ Code**: All tasks are implemented in codebase
4. **Code ↔ Specs**: No undocumented code

**Output**:
```json
{
  "drifts": [
    {
      "type": "missing_implementation",
      "layer": "technical → code",
      "description": "Authentication service not implemented",
      "reference": "2-technical/spec.md#authentication-service",
      "suggestedFix": "Create src/auth/auth.service.ts"
    }
  ]
}
```

---

### 6. **sdd-debugger** (Deep Debugging)

**Purpose**: Deep debugging and root cause analysis for complex issues

**Triggers**:
- `/sdd.fix` for complex bugs
- User explicitly requests debugging

**Responsibilities**:
- Investigate complex bugs
- Analyze concurrency issues, race conditions
- Identify performance problems
- Trace memory leaks
- Analyze subtle logic errors

**Tools Available**: Read, Glob, Grep, Bash

**Analysis Approach**:
1. Gather symptoms
2. Reproduce issue
3. Form hypotheses
4. Test hypotheses
5. Identify root cause
6. Propose fix

---

### 7. **sdd-project-guardian** (PROJECT.md Management)

**Purpose**: Maintains PROJECT.md coherence and consistency

**Triggers**:
- `/sdd.project` (create/edit)
- `/sdd.check --project`
- `/sdd.start` (validate before feature creation)

**Responsibilities**:
- Validate PROJECT.md structure
- Detect conflicts with standards
- Suggest configurations based on detected tech stack
- Manage overrides

**Tools Available**: Read, Glob, Grep, Edit

**Validations**:
- All required fields present
- Tech stack configuration valid
- Quality gates configuration valid
- Integrations properly configured

---

### 8. **sdd-context-compactor** (Context Management)

**Purpose**: Compresses context when approaching limits

**Triggers**: When context usage > 85%

**Responsibilities**:
- Summarize current feature progress
- Extract essential state (~500 tokens)
- Enable clean context resume

**Compression Levels**:
- **MINIMAL**: Keep only current task
- **STANDARD**: Keep current phase + previous phase summary
- **FULL**: Keep all phases with summaries

**Output**:
```markdown
# Context Summary (500 tokens)

## Feature: XXX-feature-name
## Current Phase: 4 (Implementation)
## Status: In Progress

### Completed:
- Functional spec approved
- Technical spec approved
- 8/12 tasks completed

### Current Task: TASK-009 (Integration tests)
### Next: TASK-010 (Performance tests)

### Critical Decisions:
- Using PostgreSQL for persistence
- REST API with JWT auth
- Test framework: Jest
```

---

### 9. **sdd-explorer** (Codebase Analysis)

**Purpose**: Read-only exploration of existing codebase

**Triggers**:
- `/sdd.reverse-eng`
- `/sdd.start` (detect brownfield project)
- During spec creation (understand existing patterns)

**Responsibilities**:
- Reverse engineer existing code
- Detect architecture patterns
- Identify dependencies
- Map file structure
- Extract API contracts

**Tools Available**: Read, Glob, Grep, Bash (read-only, NEVER modifies files)

**Output**:
```markdown
# Codebase Analysis

## Architecture: Layered Architecture
## Primary Language: TypeScript
## Framework: Express.js

## Detected Patterns:
- Repository pattern for data access
- Service layer for business logic
- Controller layer for HTTP handling

## Key Files:
- src/app.ts (Entry point)
- src/routes/ (API routes)
- src/services/ (Business logic)
- src/repositories/ (Data access)
```

---

### 10. **sdd-backlog-manager** (Backlog Management)

**Purpose**: Manages backlog.md (TODO, DEBT, IDEA items)

**Triggers**: `/sdd.backlog` command

**Responsibilities**:
- Add/edit/delete backlog items
- Categorize items (TODO, DEBT, IDEA)
- Prioritize items
- Convert backlog item to feature

**Tools Available**: Read, Write, Edit

**backlog.md Structure**:
```markdown
# Backlog

## TODO (Next Features)
- [ ] TODO-001: User profile page (Priority: High)
- [ ] TODO-002: Search functionality (Priority: Medium)

## DEBT (Technical Debt)
- [ ] DEBT-001: Refactor auth service (Priority: High)
- [ ] DEBT-002: Add missing unit tests (Priority: Medium)

## IDEA (Future Ideas)
- [ ] IDEA-001: Dark mode theme
- [ ] IDEA-002: Mobile app
```

---

## 🔌 Optional Skills (Quality Gates)

### 11. **sdd-code-reviewer** (Code Review)

**Purpose**: Automated code review using configurable backend

**Triggers**: After each task in `/sdd.build` (if enabled in PROJECT.md)

**Configuration**:
```yaml
# PROJECT.md
integrations:
  code_review:
    enabled: true
    backend: github  # github | gitlab | sonarqube | custom
    config:
      url: https://github.com/user/repo
      token_env: GITHUB_TOKEN
```

**Responsibilities**:
- Run static analysis
- Check code style
- Identify code smells
- Suggest improvements

**Backends**:
- **GitHub**: Use GitHub Actions + PR comments
- **GitLab**: Use GitLab CI + MR comments
- **SonarQube**: Use SonarQube API
- **Custom**: POST to webhook

---

### 12. **sdd-security-scanner** (Security Analysis)

**Purpose**: Security vulnerability scanning

**Triggers**:
- During `/sdd.build` (if enabled)
- `/sdd.check --security`

**Configuration**:
```yaml
# PROJECT.md
quality_gates:
  security_scan: true  # or "optional" or false
  security_backend: snyk  # snyk | trivy | sonarqube | custom
```

**Checks**:
- Dependency vulnerabilities
- Code injection vulnerabilities
- Secret leakage
- OWASP Top 10

**Backends**:
- **Snyk**: `snyk test`
- **Trivy**: `trivy fs .`
- **SonarQube**: SonarQube security rules
- **Custom**: Custom script

---

### 13. **sdd-performance-analyzer** (Performance Analysis)

**Purpose**: Performance issue detection

**Triggers**:
- `/sdd.check --performance`
- `/sdd.build` (if enabled)

**Configuration**:
```yaml
# PROJECT.md
quality_gates:
  performance_check: optional
```

**Checks**:
- N+1 queries
- Inefficient algorithms
- Memory leaks
- Unnecessary re-renders (for frontend)
- Large bundle sizes

---

## 🎨 Skill Template

Each skill follows this structure:

```
skills/sdd-<skill-name>/
└── SKILL.md
```

**SKILL.md Template**:
```markdown
---
name: sdd-<skill-name>
description: Brief description of what this skill does and when to use it.
---

# <Skill Name> Expert

## Purpose
What this skill does.

## When to Use
Trigger conditions.

## Responsibilities
What tasks this skill performs.

## Workflow
1. Step 1
2. Step 2
3. Step 3

## Tools Available
List of tools this skill can use.

## Input Format
Expected input structure.

## Output Format
Expected output structure.

## Quality Checks
Validation performed by this skill.

## Examples
Usage examples.
```

---

## 📊 Skill Dependency Graph

```
sdd-kit (main)
├── sdd-implementer (code generation)
│   └── sdd-test-writer (test generation)
├── sdd-validator (validation)
│   ├── sdd-code-reviewer (optional)
│   ├── sdd-security-scanner (optional)
│   └── sdd-performance-analyzer (optional)
├── sdd-layer-analyzer (consistency)
├── sdd-debugger (debugging)
├── sdd-project-guardian (PROJECT.md)
├── sdd-context-compactor (context management)
├── sdd-explorer (codebase analysis)
└── sdd-backlog-manager (backlog)
```

---

## 🚀 Implementation Priority

### Phase 1: Core Skills (Weeks 1-4)
1. **sdd-kit** (main orchestrator) - Week 1
2. **sdd-project-guardian** (PROJECT.md) - Week 1
3. **sdd-implementer** (code generation) - Week 2
4. **sdd-test-writer** (test generation) - Week 2
5. **sdd-validator** (validation) - Week 3
6. **sdd-layer-analyzer** (consistency) - Week 3
7. **sdd-explorer** (codebase analysis) - Week 4

### Phase 2: Utility Skills (Weeks 5-6)
8. **sdd-debugger** (debugging) - Week 5
9. **sdd-context-compactor** (context management) - Week 5
10. **sdd-backlog-manager** (backlog) - Week 6

### Phase 3: Optional Skills (Weeks 7-8)
11. **sdd-code-reviewer** (code review) - Week 7
12. **sdd-security-scanner** (security) - Week 7
13. **sdd-performance-analyzer** (performance) - Week 8

---

## 📝 Next Steps

1. [ ] Create `skills/` directory structure
2. [ ] Implement `sdd-kit` main skill (SKILL.md)
3. [ ] Implement `sdd-project-guardian` skill
4. [ ] Test basic workflow: `/sdd.project` → `/sdd.start`
5. [ ] Iterate on other skills

---

**Ready to start building! 🚀**
