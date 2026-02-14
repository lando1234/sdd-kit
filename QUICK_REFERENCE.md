# SDD Kit - Quick Reference

## 🚀 Quick Start (5 minutos)

```bash
# 1. Instalar (cuando esté disponible)
npm install -g sdd-kit

# 2. Inicializar proyecto
cd my-project
sdd init
# o con Claude Code: /sdd.project

# 3. Empezar primera feature
sdd start "user authentication"
# o con Claude Code: /sdd.start "user authentication"

# 4. Crear specs
sdd spec functional
sdd spec technical
sdd plan
sdd build
sdd finish

# O todo en uno (Express mode):
sdd go "user authentication"
# o con Claude Code: /sdd.go "user authentication"
```

---

## 📋 Comandos Esenciales

| Comando | Qué hace | Cuándo usar |
|---------|----------|-------------|
| `/sdd.project` | Inicializa PROJECT.md | **Una vez** al empezar proyecto |
| `/sdd.start "name"` | Crea feature nueva | **Cada feature** nueva |
| `/sdd.spec functional` | Spec funcional (WHAT) | Después de start |
| `/sdd.spec technical` | Spec técnica (HOW) | Después de functional |
| `/sdd.plan` | Genera tasks.json | Después de specs |
| `/sdd.build` | Implementa código | Después de plan |
| `/sdd.finish` | Archiva feature | Al terminar |
| `/sdd.go "name"` | **Express: todo automático** | Cuando quieres velocidad |
| `/sdd.check` | Ver progreso | Cualquier momento |
| `/sdd.list` | Listar features | Cualquier momento |

---

## 🎯 Workflow Visual

### Standard Mode (control paso a paso)
```
/sdd.project              # Una vez
    ↓
/sdd.start "feature"      # Cada feature
    ↓
/sdd.spec functional      # WHAT: user stories, acceptance criteria
    ↓
/sdd.spec technical       # HOW: architecture, APIs, data models
    ↓
/sdd.plan                 # Genera tasks con dependencias
    ↓
/sdd.build                # Implementa + tests + validación
    ↓
/sdd.finish               # Archive + cleanup
```

### Express Mode (automático)
```
/sdd.project              # Una vez
    ↓
/sdd.go "feature"         # ✨ Hace todo automáticamente
```

---

## 📁 Estructura de Carpetas

```
my-project/
├── sdd/                              # ← Framework folder
│   ├── wip/                          # Work in progress
│   │   └── 001-user-auth/            # Feature con número
│   │       ├── 1-functional/
│   │       │   └── spec.md           # WHAT (funcional)
│   │       ├── 2-technical/
│   │       │   └── spec.md           # HOW (técnico)
│   │       ├── 3-tasks/
│   │       │   └── tasks.json        # Tasks granulares
│   │       ├── 4-implementation/
│   │       │   └── progress.md       # Progreso de implementación
│   │       └── meta.md               # Metadata
│   ├── features/                     # Features completados (archive)
│   ├── PROJECT.md                    # Configuración del proyecto
│   └── backlog.md                    # TODO/DEBT/IDEA items
├── src/                              # ← Tu código
│   └── ...
└── package.json
```

---

## 🎨 Modos de Ejecución

| Modo | Flag | Interacción | Velocidad | Control | Cuándo usar |
|------|------|-------------|-----------|---------|-------------|
| **Express** | `--express` o `/sdd.go` | Mínima (3-5 preguntas) | 🚀🚀🚀 Alta | 🎛️ Bajo | MVPs, prototipos, exploración |
| **Standard** | (default) | Balanceada (confirmaciones clave) | 🚀🚀 Media | 🎛️🎛️ Medio | **Recomendado** para mayoría |
| **Expert** | `--expert` | Alta (control granular) | 🚀 Lenta | 🎛️🎛️🎛️ Alto | Features complejas, arquitectura crítica |

**Tip**: Empieza con Express para sentir el framework, luego usa Standard para producción.

---

## 📝 Templates

### Functional Spec (WHAT - perspectiva usuario)
```markdown
# Functional Spec: User Authentication

## Problem Statement
Users need to log in securely to access their account.

## User Stories
**US-001**: As a user, I want to log in with email/password
**Acceptance Criteria**:
- [ ] Valid credentials → dashboard
- [ ] Invalid credentials → error message
- [ ] Session expires after 24h

## User Journey Map
1. User enters email/password
2. System validates credentials
3. User redirected to dashboard

## E2E Test Scenarios
**E2E-001**: Successful login flow
1. Navigate to /login
2. Enter valid email/password
3. Click "Login"
4. Verify redirect to /dashboard

## Success Metrics
- Login success rate > 98%
- Login time < 2 seconds
```

### Technical Spec (HOW - perspectiva técnica)
```markdown
# Technical Spec: User Authentication

## Architecture Overview
JWT-based authentication with refresh tokens

## API Contracts
### POST /api/auth/login
Request:
{
  "email": "user@example.com",
  "password": "password123"
}

Response:
{
  "token": "jwt-token",
  "refreshToken": "refresh-token",
  "user": { ... }
}

## Data Models
User {
  id: string
  email: string
  passwordHash: string
  createdAt: Date
}

Session {
  userId: string
  token: string
  expiresAt: Date
}

## Testing Strategy
- Unit tests: Auth service, token generation
- Integration tests: Login endpoint
- E2E tests: Full login flow

## Dependencies
- bcrypt (password hashing)
- jsonwebtoken (JWT generation)
- PostgreSQL (user storage)
```

### tasks.json
```json
{
  "feature": "001-user-auth",
  "layers": [
    {"id": 1, "name": "local", "description": "Local development"},
    {"id": 2, "name": "integration", "description": "Integration tests"},
    {"id": 3, "name": "quality", "description": "Quality gates"}
  ],
  "tasks": [
    {
      "id": "TASK-001",
      "title": "Implement auth service",
      "layer": 1,
      "type": "implementation",
      "status": "pending",
      "blockedBy": [],
      "files": ["src/auth/auth.service.ts"]
    },
    {
      "id": "TASK-002",
      "title": "Add unit tests for auth service",
      "layer": 1,
      "type": "test",
      "status": "pending",
      "blockedBy": ["TASK-001"],
      "files": ["src/auth/auth.service.test.ts"]
    },
    {
      "id": "TASK-003",
      "title": "Add integration tests",
      "layer": 2,
      "type": "test",
      "status": "pending",
      "blockedBy": ["TASK-001", "TASK-002"],
      "files": ["tests/integration/auth.test.ts"]
    }
  ]
}
```

---

## 🎯 PROJECT.md Configuración

```yaml
# PROJECT.md (ejemplo completo)

# Basic Info
project_name: my-awesome-app
description: Amazing application that does X
default_language: en              # en | es | pt | fr | de
execution_mode: standard          # express | standard | expert

# Tech Stack
tech_stack:
  primary_language: typescript
  framework: nextjs
  database: postgresql
  testing_framework: jest
  additional:
    - redis
    - docker

# Quality Gates
quality_gates:
  code_coverage_threshold: 80     # 0-100
  build_validation: true          # Must build successfully
  security_scan: optional         # true | false | optional
  performance_check: optional

# Integrations (optional)
integrations:
  code_review:
    enabled: false
    backend: none                  # none | github | gitlab | sonarqube | custom
    config: {}

  deployment:
    enabled: false
    platform: none                 # none | vercel | aws | docker | custom
    config: {}

  testing:
    enabled: true
    runner: jest                   # jest | pytest | custom
    config:
      coverage_threshold: 80

  security:
    enabled: false
    scanner: none                  # none | snyk | trivy | sonarqube | custom
    config: {}

# Coding Standards (optional)
coding_standards:
  style_guide: airbnb              # airbnb | google | standard | custom
  formatter: prettier
  linter: eslint
  max_line_length: 100
  naming_convention: camelCase    # camelCase | snake_case | PascalCase

# Feature Numbering
next_feature_number: 1             # Auto-incremented
```

---

## 🔧 Utilities

### Ver Progreso
```bash
/sdd.check                  # Progress overview
/sdd.check --sync           # Layer consistency check
/sdd.check --compliance     # Quality gates status
/sdd.check --project        # PROJECT.md validation
```

### Debugging & Fixes
```bash
/sdd.fix                    # Fix errors across all layers
/sdd.rollback               # Revert to previous phase
/sdd.cancel                 # Cancel current feature
```

### Backlog
```bash
/sdd.backlog                # View backlog
/sdd.backlog add "Feature"  # Add TODO
/sdd.backlog add debt "..."  # Add technical debt
/sdd.backlog add idea "..."  # Add idea

# Create feature from backlog
/sdd.start --from-backlog TODO-001
```

### Advanced
```bash
/sdd.reverse-eng            # Document existing codebase
/sdd.import                 # Import external specs
```

---

## 🚨 Common Workflows

### Workflow 1: Nueva Feature (Standard)
```
1. /sdd.start "user profile page"
2. /sdd.spec functional
   → Claude pregunta sobre user stories, aceptación, etc.
3. /sdd.spec technical
   → Claude pregunta sobre arquitectura, APIs, etc.
4. /sdd.plan
   → Claude genera tasks.json
5. /sdd.build
   → Claude implementa task por task
6. /sdd.finish
   → Archive feature
```

### Workflow 2: MVP Rápido (Express)
```
1. /sdd.go "payment integration"
   → Claude hace TODO automáticamente con 3-5 preguntas
2. Done! ✅
```

### Workflow 3: Feature Compleja (Expert)
```
1. /sdd.start "real-time notifications" --expert
2. /sdd.spec functional --include
   → Fill gaps with detailed Q&A
3. /sdd.spec functional --approve
   → Explicit approval
4. /sdd.spec technical --include
5. /sdd.spec technical --approve
6. /sdd.plan --refine
   → Iterative refinement
7. /sdd.plan --approve
8. /sdd.build task TASK-001
   → Build specific task
9. /sdd.build --next
   → Continue with next task
10. /sdd.finish
```

### Workflow 4: Bug Fix
```
1. /sdd.check --sync
   → Identify drift
2. /sdd.fix
   → Claude analyzes and proposes fix
3. /sdd.build task TASK-XXX
   → Implement fix
```

---

## 💡 Tips & Best Practices

### ✅ DO
- Start with Express mode to learn
- Use descriptive feature names
- Keep functional spec user-focused (no tech details)
- Use technical spec for architecture decisions
- Run `/sdd.check` frequently
- Commit after each phase

### ❌ DON'T
- Don't skip functional spec (even in Express mode)
- Don't mix functional and technical concerns
- Don't manually edit tasks.json (use `/sdd.plan --refine`)
- Don't commit broken code (quality gates will catch it)
- Don't work on multiple features simultaneously in `wip/`

---

## 📚 Resources

### Documentation
- Getting Started: `docs.sdd-kit.dev/getting-started`
- Commands Reference: `docs.sdd-kit.dev/commands`
- Best Practices: `docs.sdd-kit.dev/best-practices`

### Examples
- Next.js app: `github.com/sdd-kit/examples/nextjs`
- Python API: `github.com/sdd-kit/examples/python-api`
- Rust CLI: `github.com/sdd-kit/examples/rust-cli`

### Community
- GitHub: `github.com/sdd-kit/sdd-kit`
- Discord: `discord.gg/sdd-kit`
- Twitter: `@sddkit`

---

## 🎓 Learning Path

### Week 1: Basics
- [ ] Initialize PROJECT.md
- [ ] Create first feature with `/sdd.go`
- [ ] Understand folder structure
- [ ] Read functional + technical specs

### Week 2: Standard Mode
- [ ] Use `/sdd.start` + `/sdd.spec` + `/sdd.plan`
- [ ] Customize templates
- [ ] Use `/sdd.check` for validation
- [ ] Practice with 3-5 features

### Week 3: Advanced
- [ ] Try Expert mode
- [ ] Use `/sdd.reverse-eng` on existing code
- [ ] Customize PROJECT.md
- [ ] Setup code review integration

### Week 4: Mastery
- [ ] Create custom templates
- [ ] Build custom adapter
- [ ] Contribute to community
- [ ] Teach others

---

## ⚡ Cheat Sheet (1 página)

```bash
# Setup
/sdd.project              # Init PROJECT.md (once)

# Standard Workflow
/sdd.start "name"         # Init feature
/sdd.spec functional      # WHAT (user perspective)
/sdd.spec technical       # HOW (tech perspective)
/sdd.plan                 # Generate tasks
/sdd.build                # Implement
/sdd.finish               # Archive

# Express Workflow
/sdd.go "name"            # Do everything (3-5 questions)

# Utilities
/sdd.check                # View progress
/sdd.list                 # List features
/sdd.fix                  # Fix errors
/sdd.backlog              # Manage backlog

# Modes
--express                 # Fast, minimal questions
(default)                 # Balanced, key confirmations
--expert                  # Granular control, explicit approvals
```

---

**¿Preguntas? → `/sdd.help` o visita `docs.sdd-kit.dev` 📖**
