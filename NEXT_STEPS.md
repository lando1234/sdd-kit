# SDD Kit - Next Steps (Actionable)

## 🎯 Objetivo Inmediato

**Crear MVP funcional del SDD Kit en 4 semanas** que permita:
- Inicializar proyecto (`/sdd.project`)
- Crear feature (`/sdd.start`)
- Generar specs (`/sdd.spec functional` y `technical`)
- Generar tasks (`/sdd.plan`)
- Implementar código (`/sdd.build`)
- Archivar feature (`/sdd.finish`)

---

## 📅 Plan de Acción (Semana por Semana)

### ✅ Semana 0: Análisis y Diseño (COMPLETADO)

- [x] Analizar meli-sdd-kit
- [x] Identificar componentes genéricos vs específicos de Meli
- [x] Diseñar arquitectura del SDD Kit
- [x] Documentar análisis (ANALYSIS.md)
- [x] Crear plan de implementación (IMPLEMENTATION_PLAN.md)
- [x] Especificar skills (SKILLS_SPECIFICATION.md)
- [x] Crear resumen ejecutivo (EXECUTIVE_SUMMARY.md)
- [x] Crear quick reference (QUICK_REFERENCE.md)

**Status**: ✅ COMPLETADO

---

### 📦 Semana 1: Setup + Templates (Días 1-7)

#### Día 1: Repository Setup
```bash
# Tasks
1. Crear repo GitHub: sdd-kit/sdd-kit
2. Estructura de carpetas inicial
3. README.md con visión
4. LICENSE (MIT)
5. .gitignore
6. CONTRIBUTING.md
```

**Files to create**:
```
sdd-kit/
├── README.md
├── LICENSE
├── .gitignore
├── CONTRIBUTING.md
├── package.json
├── .version
└── docs/
    └── vision.md
```

#### Día 2-3: Schemas
**Create JSON schemas**:
- `schemas/project.v1.json` (PROJECT.md schema)
- `schemas/tasks.v1.json` (tasks.json schema)
- `schemas/meta.v1.json` (meta.md schema)

**Tools**: Use JSON Schema spec, test with AJV validator

#### Día 4-5: Templates
**Create templates**:
- `templates/PROJECT.md` (with examples)
- `templates/functional-spec.md` (full version)
- `templates/functional-spec-lite.md` (80 lines)
- `templates/technical-spec.md` (full version)
- `templates/technical-spec-lite.md` (80 lines)
- `templates/tasks.json` (with example tasks)
- `templates/progress.md` (with example progress)
- `templates/meta.md` (feature metadata)
- `templates/backlog.md` (TODO/DEBT/IDEA)

#### Día 6-7: Standards
**Create standards docs**:
- `standards/core-principles.md`
- `standards/architecture-patterns.md`
- `standards/coding-standards.md`
- `standards/testing-strategy.md`
- `standards/security-guidelines.md`

**Deliverable**: Templates + schemas ready to use

---

### 🛠️ Semana 2: Core Commands (Días 8-14)

#### Día 8-9: `/sdd.project`
**Implement**:
- Interactive wizard to create PROJECT.md
- Detect tech stack from codebase (package.json, requirements.txt, etc.)
- Validate PROJECT.md against schema
- Allow editing with `/sdd.project --edit`

**Files**:
- `commands/sdd.project.md` (command definition)
- `tools/shared/detect-tech-stack.sh` (tech detection)
- `tools/shared/validate-project.sh` (validation)

**Test**: Run `/sdd.project` in empty folder → creates valid PROJECT.md

#### Día 10-11: `/sdd.start`
**Implement**:
- Read PROJECT.md (fail if missing)
- Infer feature name from description
- Create folder structure: `sdd/wip/XXX-feature-name/`
- Create `meta.md` with metadata
- Create git branch: `feature/feature-name`
- Detect next feature number

**Files**:
- `commands/sdd.start.md` (command definition)
- `tools/shared/create-feature-structure.sh` (folder creation)
- `tools/shared/git-utils.sh` (git operations)

**Test**: Run `/sdd.start "user auth"` → creates folder + branch

#### Día 12-13: `/sdd.spec`
**Implement**:
- `/sdd.spec functional`: Generate from template, Q&A, save to `1-functional/spec.md`
- `/sdd.spec technical`: Generate from template, Q&A, save to `2-technical/spec.md`
- `--approve` flag: Validate and advance phase

**Files**:
- `commands/sdd.spec.md` (command definition)
- `tools/shared/generate-spec.sh` (spec generation)
- `tools/shared/validate-spec.sh` (validation)

**Test**: Run `/sdd.spec functional` → creates spec with Q&A

#### Día 14: `/sdd.list` + `/sdd.help`
**Implement**:
- `/sdd.list`: List all features in wip/ and features/
- `/sdd.help`: Show quick reference

**Files**:
- `commands/sdd.list.md`
- `commands/sdd.help.md`

**Deliverable**: Core commands `/sdd.project`, `/sdd.start`, `/sdd.spec`, `/sdd.list`, `/sdd.help` working

---

### 🤖 Semana 3: Main Skill + Planning (Días 15-21)

#### Día 15-16: `sdd-kit` Skill (Main Orchestrator)
**Create**:
- `skills/sdd-kit/SKILL.md` (main skill definition)
- `skills/sdd-kit/commands-reference.md` (reference for Claude)
- `skills/sdd-kit/workflow-guide.md` (workflow guide)

**Content**:
- Command routing logic
- Context management
- Error handling
- Integration points with subagents

**Test**: Invoke `/sdd.start` from Claude → routes correctly

#### Día 17-18: `/sdd.plan`
**Implement**:
- Read `1-functional/spec.md` and `2-technical/spec.md`
- Generate `tasks.json` with granular tasks
- Organize tasks by layers (local, integration, quality)
- Identify dependencies (blockedBy)
- Save to `3-tasks/tasks.json`

**Files**:
- `commands/sdd.plan.md`
- `tools/shared/generate-tasks.sh`

**Test**: Run after specs → generates valid tasks.json

#### Día 19-20: `sdd-project-guardian` Skill
**Create**:
- `skills/sdd-project-guardian/SKILL.md`
- Validates PROJECT.md structure
- Detects conflicts
- Suggests configurations

**Test**: Run on invalid PROJECT.md → suggests fixes

#### Día 21: Integration Test
**Test E2E**:
```bash
/sdd.project
/sdd.start "sample feature"
/sdd.spec functional
/sdd.spec technical
/sdd.plan
/sdd.list
```
Should complete without errors and generate all expected files.

**Deliverable**: PROJECT.md → feature → specs → tasks workflow works E2E

---

### 🏗️ Semana 4: Build + Validation (Días 22-28)

#### Día 22-24: `/sdd.build` (Basic)
**Implement**:
- Read `3-tasks/tasks.json`
- Execute tasks sequentially (ignore layers for now)
- Update task status (pending → in_progress → completed)
- Generate `4-implementation/progress.md`

**Files**:
- `commands/sdd.build.md`
- `tools/shared/execute-task.sh`

**Test**: Run with simple task → updates status correctly

#### Día 25-26: `sdd-implementer` Skill
**Create**:
- `skills/sdd-implementer/SKILL.md`
- Code generation from specs
- Follow coding standards
- Handle errors

**Test**: Given task + spec → generates code

#### Día 27: `sdd-validator` Skill
**Create**:
- `skills/sdd-validator/SKILL.md`
- Build validation
- Test execution
- Coverage check

**Test**: Run after build → validates correctly

#### Día 28: `/sdd.finish`
**Implement**:
- Run final validation
- Move from `sdd/wip/` to `sdd/features/`
- Generate summary report

**Files**:
- `commands/sdd.finish.md`
- `tools/shared/archive-feature.sh`

**Deliverable**: Full workflow E2E: PROJECT.md → feature → specs → tasks → build → finish

---

## 🎯 MVP Checklist (End of Week 4)

### Core Commands (7)
- [ ] `/sdd.project` - Initialize PROJECT.md
- [ ] `/sdd.start` - Create feature
- [ ] `/sdd.spec functional` - Functional spec
- [ ] `/sdd.spec technical` - Technical spec
- [ ] `/sdd.plan` - Generate tasks
- [ ] `/sdd.build` - Implement (basic)
- [ ] `/sdd.finish` - Archive feature
- [ ] `/sdd.list` - List features
- [ ] `/sdd.help` - Show help

### Templates (9)
- [ ] PROJECT.md
- [ ] functional-spec.md (full + lite)
- [ ] technical-spec.md (full + lite)
- [ ] tasks.json
- [ ] progress.md
- [ ] meta.md
- [ ] backlog.md

### Schemas (3)
- [ ] project.v1.json
- [ ] tasks.v1.json
- [ ] meta.v1.json

### Skills (3)
- [ ] sdd-kit (main orchestrator)
- [ ] sdd-project-guardian
- [ ] sdd-implementer
- [ ] sdd-validator

### Documentation
- [ ] README.md (with quick start)
- [ ] CONTRIBUTING.md
- [ ] Getting Started guide
- [ ] Commands reference

### Testing
- [ ] E2E test: full workflow works
- [ ] Unit tests for core scripts
- [ ] Validation tests for schemas

---

## 🚀 Post-MVP (Weeks 5+)

### Week 5-6: Remaining Skills
- [ ] sdd-test-writer
- [ ] sdd-layer-analyzer
- [ ] sdd-explorer
- [ ] sdd-debugger
- [ ] sdd-context-compactor
- [ ] sdd-backlog-manager

### Week 7-8: Advanced Commands
- [ ] `/sdd.go` (express mode)
- [ ] `/sdd.check` (with --sync, --compliance)
- [ ] `/sdd.fix`
- [ ] `/sdd.cancel`
- [ ] `/sdd.rollback`
- [ ] `/sdd.backlog`
- [ ] `/sdd.reverse-eng`
- [ ] `/sdd.import`

### Week 9-10: Integrations
- [ ] GitHub adapter (code review + PR)
- [ ] GitLab adapter
- [ ] Generic webhook adapter
- [ ] Jest test runner integration
- [ ] Pytest test runner integration

### Week 11-12: Documentation + Launch
- [ ] Complete documentation website
- [ ] Video tutorials (3-5 videos)
- [ ] Example projects (Next.js, Python, Rust)
- [ ] Blog post announcement
- [ ] Social media launch
- [ ] Submit to Product Hunt

---

## 📊 Success Criteria (MVP)

### Functional
- [ ] Can initialize project with PROJECT.md
- [ ] Can create feature with folder structure
- [ ] Can generate functional spec from template
- [ ] Can generate technical spec from template
- [ ] Can generate tasks.json from specs
- [ ] Can implement basic tasks
- [ ] Can archive completed feature
- [ ] All files follow schemas

### Quality
- [ ] No critical bugs
- [ ] All core scripts work on macOS + Linux
- [ ] Schemas validate correctly
- [ ] Documentation covers all commands

### User Experience
- [ ] Workflow is intuitive
- [ ] Error messages are helpful
- [ ] Templates are clear and useful
- [ ] Getting started takes < 10 minutes

---

## 🛠️ Development Setup

### Prerequisites
```bash
# Required
- Bash 4.0+
- Git 2.0+
- Node.js 16+ (for schema validation)
- AJV CLI (npm install -g ajv-cli)

# Optional
- Bats (Bash testing framework)
- ShellCheck (bash linting)
```

### Local Development
```bash
# Clone repo
git clone https://github.com/sdd-kit/sdd-kit.git
cd sdd-kit

# Install dependencies
npm install

# Run tests
npm test

# Lint scripts
npm run lint

# Try locally
./bin/sdd project
./bin/sdd start "test feature"
```

### Testing Strategy
```bash
# Unit tests (individual scripts)
bats tests/unit/

# Integration tests (command flows)
bats tests/integration/

# E2E tests (full workflow)
bats tests/e2e/

# Schema validation
npm run validate-schemas
```

---

## 👥 Team Collaboration

### If Working Solo (You + AI)
**Recommended approach**:
1. Use Claude Code to implement each component
2. Test manually after each week
3. Iterate based on real usage
4. Get feedback from 2-3 pilot users after MVP

### If Working with Team (2-3 people)
**Role split**:
- **Person 1 (Architect)**: Commands + schemas + coordination
- **Person 2 (Skills)**: Claude Code skills implementation
- **Person 3 (Docs)**: Documentation + examples + testing

**Communication**:
- Daily async standup (Discord/Slack)
- Weekly sync call (1 hour)
- Use GitHub issues for task tracking
- Use GitHub Projects for roadmap

---

## 📦 Distribution Strategy

### Phase 1: Manual Installation (MVP)
```bash
git clone https://github.com/sdd-kit/sdd-kit.git
cd sdd-kit
./install.sh
```

### Phase 2: NPM Package (Post-MVP)
```bash
npm install -g sdd-kit
```

### Phase 3: Claude Code Marketplace (Future)
Auto-install skills on first use of `/sdd.*` commands

---

## 🎯 First 5 Pilot Users

**Goal**: Get real feedback before public launch

**Criteria**:
- Using AI coding assistants (Claude, Copilot, etc.)
- Building new features regularly
- Open to trying new workflows
- Willing to give detailed feedback

**Process**:
1. Week 4: MVP ready → recruit 5 pilots
2. Week 5: Pilots use for 1 week
3. Week 6: Collect feedback, iterate
4. Week 7: Incorporate feedback
5. Week 8: Launch publicly

---

## 📝 Decision Log

### Decisions Made
1. **Framework name**: SDD Kit (Spec-Driven Development Kit)
2. **Folder name**: `sdd/` (not `meli/`)
3. **License**: MIT (open source)
4. **Primary language**: Bash + Markdown (for portability)
5. **Distribution**: NPM package + Claude Code skills
6. **Modes**: Express, Standard, Expert
7. **Templates**: Full (1100 lines) + Lite (80 lines)
8. **Quality gates**: Build, tests, coverage (security + performance optional)

### Decisions Pending
- [ ] Logo and branding
- [ ] Website hosting (GitHub Pages vs Vercel vs custom)
- [ ] Community platform (Discord vs Slack vs Forum)
- [ ] Analytics (track usage? privacy concerns?)
- [ ] Monetization strategy (if any)

---

## 🎉 Celebration Milestones

- [ ] **Week 1**: First template created 🎨
- [ ] **Week 2**: First command works E2E 🛠️
- [ ] **Week 3**: First feature generated automatically 🤖
- [ ] **Week 4**: MVP complete, first pilot user 🚀
- [ ] **Week 8**: Public launch 🎊
- [ ] **Month 3**: 100 users 📈
- [ ] **Month 6**: 1000 users, first contributor 🤝
- [ ] **Month 12**: Vision achieved 🏆

---

## 📞 Need Help?

### Questions During Implementation
- Review existing documentation in this folder
- Check meli-sdd-kit for inspiration (but adapt for generic use)
- Ask Claude Code for implementation help
- Use GitHub Discussions when repo is created

### Stuck on a Decision
- Document the decision in DECISIONS.md
- List pros/cons
- Pick the simplest option that works
- Iterate later if needed

---

## 🚦 Go/No-Go Gates

### After Week 1
**Check**:
- Templates created and validated?
- Schemas define correct structure?
- Standards documented?

**Go if**: All templates + schemas ready

### After Week 2
**Check**:
- Core commands executable?
- PROJECT.md → feature → specs works?
- Error handling in place?

**Go if**: Basic workflow works without errors

### After Week 3
**Check**:
- Tasks generation works?
- Main skill routes correctly?
- Integration tests pass?

**Go if**: E2E workflow functional

### After Week 4 (MVP)
**Check**:
- Full workflow works E2E?
- Documentation complete?
- Ready for pilot users?

**Go if**: Can onboard pilot user in < 30 minutes

---

## 🎯 This Week's Action Items

### TODAY (Day 1)
1. [ ] Create GitHub repo: `sdd-kit/sdd-kit`
2. [ ] Create initial README.md
3. [ ] Add LICENSE (MIT)
4. [ ] Create folder structure
5. [ ] Initialize package.json

### This Week (Days 2-7)
1. [ ] Create all JSON schemas
2. [ ] Create all templates
3. [ ] Create core standards docs
4. [ ] Test schema validation with AJV
5. [ ] Document getting started guide

---

**Let's start building! First task: Create the GitHub repository 🚀**

**Command to run**:
```bash
# Create repo on GitHub (via web or gh CLI)
gh repo create sdd-kit/sdd-kit --public --description "Spec-Driven Development Kit - Build software predictably with AI coding assistants"

# Clone locally
git clone https://github.com/sdd-kit/sdd-kit.git
cd sdd-kit

# Initial structure
mkdir -p {commands,skills,templates,schemas,standards,tools/shared,docs}
touch README.md LICENSE .gitignore CONTRIBUTING.md package.json
```

**Ready when you are! 🎉**
