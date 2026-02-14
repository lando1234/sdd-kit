# Análisis Meli SDD Kit → Framework Genérico

## 🔍 Análisis del Meli SDD Kit

### Arquitectura General

El meli-sdd-kit es un framework de **Spec-Driven Development** que guía el desarrollo de software mediante especificaciones estructuradas y fases bien definidas.

#### **Componentes Principales**

```
meli-sdd-kit/
├── commands/          # Comandos del framework (/meli.*)
├── agents/            # Subagentes especializados
├── skills/            # Skills de Claude Code
├── standards/         # Estándares y guías
├── templates/         # Templates para specs
├── tools/             # Herramientas auxiliares
└── snippets/          # Code snippets
```

---

## 📊 Componentes Específicos de MercadoLibre (REMOVER)

### 1. **Fury Platform Integration** ❌
- **FuryMCP**: Servidor MCP para servicios Fury
- **FuryPumaMCP**: Creación de aplicaciones Fury
- **fury-services-architect**: Arquitectura de servicios Fury
- **fury-*-expert**: Skills específicas de Fury (go-core, java-core, python-core, etc.)
- Mandatory Fury compliance checks
- Fury CLI (fury test, fury bash, fury login)
- Fury-specific config (.fury file)

### 2. **Internal Tools** ❌
- **CodeReviewerMCP**: Code review interno de Meli
- **LargeTestingPlatformMCP**: Plataforma de testing E2E de Meli
- **TeamsMCP**: Team discovery interno
- Secrets management específico de Fury
- Deployment específico de Fury

### 3. **Business Logic** ❌
- Standards específicos de Meli (fury-guidelines.md, fury-mandatory-checklist.md)
- Architecture patterns específicos de Fury
- Technology mapping específico (fury-technology-mapping.md)
- Brownfield migrations específicas de Meli

---

## ✅ Componentes Genéricos (MANTENER)

### 1. **Core Workflow (Phased Development)**
```
START → SPEC (Functional) → SPEC (Technical) → PLAN → BUILD → FINISH
```
**Valor**: Separación clara entre WHAT (funcional) vs HOW (técnico)

### 2. **Folder Structure**
```
sdd/                              # Cambiar de "meli" a "sdd"
├── wip/                          # Work In Progress
│   └── XXX-feature-name/         # Feature con número
│       ├── 1-functional/         # Phase 1: WHAT
│       │   └── spec.md
│       ├── 2-technical/          # Phase 2: HOW
│       │   └── spec.md
│       ├── 3-tasks/              # Phase 3: Tasks
│       │   └── tasks.json
│       ├── 4-implementation/     # Phase 4: Code
│       │   └── progress.md
│       └── meta.md               # Feature metadata
├── features/                     # Completed features (archived)
├── PROJECT.md                    # Project configuration
└── backlog.md                    # TODO/DEBT/IDEA items
```
**Valor**: Estructura clara, trazabilidad, separación de fases

### 3. **Commands Pattern**
| Command | Phase | Purpose |
|---------|-------|---------|
| `/sdd.start` | 0 | Initialize feature |
| `/sdd.spec functional` | 1 | Create functional spec |
| `/sdd.spec technical` | 2 | Create technical spec |
| `/sdd.plan` | 3 | Generate tasks |
| `/sdd.build` | 4 | Implement feature |
| `/sdd.finish` | 5 | Archive feature |
| `/sdd.go` | 0→5 | Express mode (full workflow) |

**Valor**: UX clara, progresión incremental, puntos de validación

### 4. **Execution Modes**
- **Express**: Minimal interaction, auto-advance
- **Standard**: Balanced control, confirmations at key points
- **Expert**: Full granular control

**Valor**: Flexibilidad según expertise del usuario

### 5. **Layer-Based Execution** (tasks.json)
```json
{
  "layers": [
    {"id": 1, "name": "local", "description": "Local development"},
    {"id": 2, "name": "integration", "description": "Integration tests"},
    {"id": 3, "name": "quality", "description": "Quality gates"}
  ],
  "tasks": [
    {
      "id": "TASK-001",
      "layer": 1,
      "type": "implementation",
      "status": "pending",
      "blockedBy": []
    }
  ]
}
```
**Valor**: Dependency management, parallel execution strategy

### 6. **Spec Templates**
- **Functional Spec**: Problem statement, user stories, acceptance criteria, E2E scenarios
- **Technical Spec**: Architecture, APIs, data models, testing strategy
- **Lite Template**: Simplified version (~80 lines) for MVPs

**Valor**: Consistencia, onboarding rápido, menos decisiones

### 7. **Quality Gates**
- Build validation
- Test execution (unit, integration)
- Code coverage thresholds
- Security scanning (generic - no Meli-specific)

**Valor**: Quality assurance, prevent regressions

### 8. **Subagents Pattern**
Delegación de tareas complejas a agentes especializados:
- `sdd-validator-runner`: Validation in isolated context
- `sdd-layer-analyzer`: Cross-layer consistency
- `sdd-debugger`: Deep debugging
- `sdd-project-guardian`: PROJECT.md validation
- `sdd-context-compactor`: Context compression
- `sdd-implementer`: Code implementation
- `sdd-test-writer`: Test generation
- `sdd-explorer`: Codebase exploration

**Valor**: Context efficiency, specialization, parallelization

### 9. **Utilities**
- `/sdd.check`: Progress tracking, consistency validation
- `/sdd.fix`: Error fixing across all layers
- `/sdd.list`: List all features
- `/sdd.cancel`: Cancel feature
- `/sdd.rollback`: Revert to previous phase
- `/sdd.backlog`: Backlog management
- `/sdd.reverse-eng`: Document existing codebase
- `/sdd.import`: Import external specs

**Valor**: Workflow recovery, debugging, maintenance

### 10. **Core Principles** (Philosophy)
1. **Functional = WHAT**: User experience, no tech details
2. **Technical = HOW**: Architecture, tech choices, implementation
3. **Single Source of Truth**: Specs and tasks.json define what gets built
4. **Quality Gates**: Validation at every phase transition
5. **Horizontal Consistency**: Changes propagate across all layers
6. **Context Budget Protocol**: Monitor usage, delegate at 60%, compact at 85%
7. **Validator Independence**: Validation runs in isolated context

**Valor**: Principios universales aplicables a cualquier proyecto

---

## 🎯 Propuesta: SDD Kit (Spec-Driven Development Kit)

### Nombre
**SDD Kit** (Spec-Driven Development Kit)

### Tagline
*"Build software predictably with AI coding assistants using specification-driven workflow"*

### Scope
Framework genérico para desarrollo de software basado en especificaciones, agnóstico de plataforma, lenguaje y organización.

---

## 🏗️ Arquitectura del SDD Kit

### 1. **Core Commands** (12)

#### Setup
- `/sdd.project` - Initialize PROJECT.md
- `/sdd.project --edit` - Edit PROJECT.md

#### Workflow (Standard Mode)
- `/sdd.start "name"` - Initialize feature
- `/sdd.spec functional` - Create functional spec
- `/sdd.spec technical` - Create technical spec
- `/sdd.plan` - Generate tasks
- `/sdd.build` - Implement feature
- `/sdd.finish` - Archive feature

#### Express Mode
- `/sdd.go "name"` - Full workflow (0→5)

#### Utilities
- `/sdd.check` - View progress, validate consistency
- `/sdd.fix` - Fix errors across layers
- `/sdd.list` - List all features
- `/sdd.cancel` - Cancel feature
- `/sdd.rollback` - Revert to previous phase
- `/sdd.backlog` - Manage backlog
- `/sdd.reverse-eng` - Document existing codebase
- `/sdd.import` - Import external specs
- `/sdd.help` - Framework help

### 2. **Subagents** (12)

#### Core Agents
- `sdd-validator-runner` - Consolidated validation (build, tests, coverage)
- `sdd-layer-analyzer` - Cross-layer consistency validation
- `sdd-debugger` - Deep debugging and root cause analysis
- `sdd-project-guardian` - PROJECT.md validation
- `sdd-context-compactor` - Context compression (500 tokens)

#### Specialized Agents
- `sdd-implementer` - Code implementation from specs
- `sdd-test-writer` - Unit and integration test generation
- `sdd-explorer` - Codebase exploration (read-only)
- `sdd-backlog-manager` - Backlog CRUD operations

#### Optional Quality Agents (Pluggable)
- `sdd-code-reviewer` - Code review (configurable backend)
- `sdd-security-scanner` - Security analysis (configurable backend)
- `sdd-performance-analyzer` - Performance analysis

### 3. **Folder Structure**
```
sdd/
├── wip/                          # Work In Progress
│   └── XXX-feature-name/
│       ├── 1-functional/spec.md
│       ├── 2-technical/spec.md
│       ├── 3-tasks/tasks.json
│       ├── 4-implementation/progress.md
│       └── meta.md
├── features/                     # Archived features
├── PROJECT.md                    # Project configuration
└── backlog.md                    # TODO/DEBT/IDEA
```

### 4. **PROJECT.md Configuration**
```yaml
# Basic Config
project_name: my-awesome-project
default_language: en              # en | es | pt | fr | de
execution_mode: standard          # express | standard | expert

# Technology Stack (Generic)
tech_stack:
  primary_language: typescript
  framework: nextjs
  database: postgresql
  testing_framework: jest

# Quality Gates (Configurable)
quality_gates:
  code_coverage_threshold: 80
  build_validation: true
  security_scan: optional         # true | false | optional
  performance_check: optional

# Integrations (Optional)
integrations:
  code_review:
    enabled: false
    backend: none                  # none | github | gitlab | custom
  deployment:
    enabled: false
    platform: none                 # none | vercel | aws | custom
```

### 5. **Templates**

#### Functional Spec Template
```markdown
# Functional Specification: {Feature Name}

## Problem Statement
...

## User Stories
**US-001**: As a {role}, I want {goal} so that {benefit}

**Acceptance Criteria**:
- [ ] Criterion 1
- [ ] Criterion 2

## User Journey Map
...

## E2E Test Scenarios
**E2E-001**: {Scenario name}
...

## Success Metrics
- Metric 1: ...
```

#### Technical Spec Template
```markdown
# Technical Specification: {Feature Name}

## Architecture Overview
...

## API Contracts
### Endpoint: POST /api/...
...

## Data Models
...

## Testing Strategy
- Unit tests: ...
- Integration tests: ...

## Dependencies
...
```

#### tasks.json Schema
```json
{
  "$schema": "https://sdd-kit.dev/schemas/tasks.v1.json",
  "feature": "XXX-feature-name",
  "layers": [
    {"id": 1, "name": "local", "description": "Local development"},
    {"id": 2, "name": "integration", "description": "Integration tests"},
    {"id": 3, "name": "quality", "description": "Quality gates"}
  ],
  "tasks": [
    {
      "id": "TASK-001",
      "title": "Implement feature X",
      "layer": 1,
      "type": "implementation",
      "status": "pending",
      "blockedBy": [],
      "files": ["src/feature.ts"],
      "estimatedComplexity": "medium"
    }
  ]
}
```

---

## 🔌 Pluggable Integrations (Adapters)

El framework debe ser **extensible** mediante adapters para integrarse con herramientas externas:

### Code Review Adapters
- **GitHub PR Review**: Integración con GitHub API
- **GitLab MR Review**: Integración con GitLab API
- **Generic Webhook**: POST a endpoint custom

### Testing Adapters
- **Jest**: Local JS testing
- **Pytest**: Local Python testing
- **Generic Test Runner**: Ejecuta cualquier comando

### Deployment Adapters
- **Vercel**: Deploy automático
- **AWS**: Deploy vía AWS CLI
- **Docker**: Build & push container
- **Generic Deploy**: Script custom

### Security Scan Adapters
- **Snyk**: Vulnerability scanning
- **Trivy**: Container scanning
- **SonarQube**: Code quality & security
- **Generic Scanner**: CLI tool custom

---

## 📦 Entregables del Framework

### 1. **NPM Package** (sdd-kit)
```bash
npm install -g sdd-kit
sdd init                    # Initialize PROJECT.md
sdd start "feature-name"    # Start feature
sdd spec functional         # Create functional spec
```

### 2. **Claude Code Skills** (12 skills)
```
skills/
├── sdd-kit/               # Main skill
├── sdd-validator/         # Validation skill
├── sdd-implementer/       # Implementation skill
├── sdd-test-writer/       # Test generation skill
└── ...
```

### 3. **Templates Repository**
```
sdd-kit-templates/
├── functional-spec.md
├── technical-spec.md
├── tasks.json
├── progress.md
├── meta.md
├── PROJECT.md
└── backlog.md
```

### 4. **Documentation Website**
```
docs.sdd-kit.dev/
├── Getting Started
├── Commands Reference
├── Workflow Guide
├── Templates
├── Best Practices
├── Integrations
└── API Reference
```

---

## 🚀 Roadmap

### Phase 1: Core Framework (MVP)
- [ ] Core commands (/sdd.start, /sdd.spec, /sdd.plan, /sdd.build, /sdd.finish)
- [ ] Folder structure generation
- [ ] Basic templates (functional, technical, tasks.json)
- [ ] PROJECT.md configuration
- [ ] /sdd.check (progress tracking)

### Phase 2: Quality Gates
- [ ] Build validation
- [ ] Test execution
- [ ] Code coverage threshold
- [ ] Generic security scanning

### Phase 3: Subagents
- [ ] sdd-implementer
- [ ] sdd-test-writer
- [ ] sdd-validator-runner
- [ ] sdd-layer-analyzer

### Phase 4: Advanced Features
- [ ] /sdd.go (express mode)
- [ ] /sdd.reverse-eng (document existing code)
- [ ] /sdd.backlog management
- [ ] Context compaction

### Phase 5: Integrations
- [ ] GitHub adapter
- [ ] GitLab adapter
- [ ] Vercel adapter
- [ ] Generic webhook adapter

---

## 🎨 Design Principles

1. **Platform Agnostic**: Works with any tech stack
2. **Language Agnostic**: Supports any programming language
3. **Tool Agnostic**: No vendor lock-in
4. **Extensible**: Plugin architecture for custom integrations
5. **Opinionated Workflow**: Clear phases, but flexible execution
6. **Quality First**: Built-in gates, but configurable
7. **AI-Native**: Designed for AI coding assistants (Claude, Copilot, etc.)
8. **Single Source of Truth**: Specs and tasks.json drive implementation
9. **Progressive Disclosure**: Simple by default, powerful when needed
10. **Community-Driven**: Open source, community templates

---

## 📝 Diferencias Clave vs Meli SDD Kit

| Aspecto | Meli SDD Kit | SDD Kit (Generic) |
|---------|--------------|-------------------|
| **Scope** | MercadoLibre internal | Universal |
| **Platform** | Fury platform only | Any platform |
| **Language** | Spanish by default | Multi-language |
| **Code Review** | CodeReviewerMCP (internal) | Pluggable adapters |
| **Testing** | LTP (internal) | Generic test runners |
| **Deployment** | Fury deployment | Pluggable adapters |
| **Services** | Fury services catalog | Generic architecture patterns |
| **Security** | Meli security standards | Configurable standards |
| **Licensing** | Internal | Open source (MIT) |

---

## 📚 Next Steps

1. **Crear estructura base del framework**
2. **Implementar skills core** (/sdd.start, /sdd.spec, /sdd.plan)
3. **Diseñar templates genéricos**
4. **Crear PROJECT.md schema**
5. **Implementar validation framework**
6. **Documentar best practices**
7. **Crear ejemplos de uso**
8. **Publicar en GitHub**
