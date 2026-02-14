# SDD Kit - Spec-Driven Development Kit

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Version](https://img.shields.io/badge/version-0.1.0-blue.svg)](https://github.com/sdd-kit/sdd-kit/releases)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**Build software predictably with AI coding assistants using specification-driven methodology.**

SDD Kit is a framework that guides software development through structured phases: specifications, planning, implementation, and validation. Designed to work seamlessly with AI coding assistants like Claude Code.

---

## 🎯 What is SDD Kit?

SDD Kit enforces a **4-phase workflow** that separates concerns and ensures quality:

```
START → SPEC (Functional + Technical) → PLAN → BUILD → FINISH
```

1. **Functional Spec (WHAT)**: User stories, acceptance criteria, user experience
2. **Technical Spec (HOW)**: Architecture, APIs, data models, technology choices
3. **Tasks**: Granular implementation tasks with dependencies
4. **Implementation**: Code generation with automated quality gates

---

## ✨ Features

- ✅ **Platform Agnostic**: Works with any tech stack (Node, Python, Rust, Java, Go, etc.)
- ✅ **AI-Native**: Designed for Claude Code and other AI coding assistants
- ✅ **Quality Gates**: Automated validation at every phase
- ✅ **Pluggable Adapters**: GitHub, GitLab, Snyk, Trivy integrations
- ✅ **Express Mode**: Full workflow with minimal interaction
- ✅ **Standard Mode**: Balanced control with key confirmations
- ✅ **Expert Mode**: Granular control for complex features
- ✅ **Brownfield Support**: Works with existing codebases
- ✅ **Multi-Language**: English, Spanish, Portuguese, French, German

---

## 🚀 Quick Start

### Installation (Coming Soon)

```bash
npm install -g sdd-kit
```

### Initialize Project

```bash
cd my-project
sdd init
```

### Create Your First Feature

**Standard Mode** (step by step):
```bash
sdd start "user authentication"
sdd spec functional
sdd spec technical
sdd plan
sdd build
sdd finish
```

**Express Mode** (all-in-one):
```bash
sdd go "user authentication"
```

---

## 📂 Folder Structure

SDD Kit creates a clean, organized structure:

```
my-project/
├── sdd/                              # SDD Kit workspace
│   ├── wip/                          # Work in progress
│   │   └── 001-user-auth/            # Feature with number
│   │       ├── 1-functional/         # WHAT
│   │       │   └── spec.md
│   │       ├── 2-technical/          # HOW
│   │       │   └── spec.md
│   │       ├── 3-tasks/              # Tasks
│   │       │   └── tasks.json
│   │       ├── 4-implementation/     # Code progress
│   │       │   └── progress.md
│   │       └── meta.md               # Metadata
│   ├── features/                     # Completed features
│   ├── PROJECT.md                    # Project configuration
│   └── backlog.md                    # TODO/DEBT/IDEA
├── src/                              # Your code
└── ...
```

---

## 🎨 Commands

| Command | Description |
|---------|-------------|
| `sdd init` | Initialize PROJECT.md |
| `sdd start "name"` | Create new feature |
| `sdd spec functional` | Write functional spec (WHAT) |
| `sdd spec technical` | Write technical spec (HOW) |
| `sdd plan` | Generate tasks with dependencies |
| `sdd build` | Implement + test + validate |
| `sdd finish` | Archive feature |
| `sdd go "name"` | **Express mode** (all phases) |
| `sdd check` | View progress and consistency |
| `sdd list` | List all features |
| `sdd backlog` | Manage backlog |

**For Claude Code users**: Use `/sdd.*` commands instead (e.g., `/sdd.start "name"`)

---

## 📚 Documentation

### Core Documents
- [Getting Started](docs/getting-started.md) - Setup and first feature
- [Commands Reference](docs/commands-reference.md) - All commands
- [Workflow Guide](docs/workflow-guide.md) - Standard vs Express vs Expert modes
- [Best Practices](docs/best-practices.md) - Tips and recommendations

### Advanced
- [Architecture](docs/architecture.md) - Framework design
- [Integrations](docs/integrations.md) - GitHub, GitLab, adapters
- [Templates](docs/templates.md) - Customizing specs
- [Troubleshooting](docs/troubleshooting.md) - Common issues

### Examples
- [Next.js App](examples/nextjs-app/) - React + TypeScript
- [Python API](examples/python-api/) - FastAPI + PostgreSQL
- [Rust CLI](examples/rust-cli/) - Rust CLI tool

---

## 🔌 Integrations

### Code Review
- **GitHub**: Automated PR reviews
- **GitLab**: Automated MR reviews
- **SonarQube**: Code quality analysis
- **Custom**: Webhook to any service

### Testing
- **Jest**: JavaScript/TypeScript
- **Pytest**: Python
- **Cargo**: Rust
- **Go Test**: Go
- **JUnit**: Java/Kotlin
- **Custom**: Any test runner

### Security
- **Snyk**: Vulnerability scanning
- **Trivy**: Container security
- **SonarQube**: Security rules
- **Custom**: Custom security scanner

### Deployment
- **Vercel**: Frontend deployment
- **AWS**: Cloud deployment
- **Docker**: Containerization
- **Custom**: Any deployment target

---

## 🤖 Claude Code Skills

SDD Kit includes **13 specialized skills** for Claude Code:

### Core Skills
- **sdd-kit**: Main orchestrator
- **sdd-implementer**: Code generation
- **sdd-test-writer**: Test generation
- **sdd-validator**: Quality gates
- **sdd-layer-analyzer**: Consistency validation
- **sdd-project-guardian**: PROJECT.md management
- **sdd-debugger**: Deep debugging
- **sdd-context-compactor**: Context management
- **sdd-explorer**: Codebase analysis
- **sdd-backlog-manager**: Backlog management

### Optional Skills
- **sdd-code-reviewer**: Code review (configurable)
- **sdd-security-scanner**: Security analysis (configurable)
- **sdd-performance-analyzer**: Performance analysis (configurable)

---

## 🏗️ Example Workflow

### 1. Initialize Project
```bash
$ sdd init
Welcome to SDD Kit!
Project name: my-awesome-app
Tech stack detected: TypeScript + Next.js
✓ Created sdd/PROJECT.md
```

### 2. Start Feature
```bash
$ sdd start "user authentication"
✓ Created sdd/wip/001-user-auth/
✓ Created git branch: feature/user-auth
```

### 3. Write Specs
```bash
$ sdd spec functional
# Interactive Q&A about user stories, acceptance criteria
✓ Generated 1-functional/spec.md

$ sdd spec technical
# Interactive Q&A about architecture, APIs, data models
✓ Generated 2-technical/spec.md
```

### 4. Generate Tasks
```bash
$ sdd plan
✓ Generated 12 tasks across 3 layers
✓ Identified dependencies
✓ Created 3-tasks/tasks.json
```

### 5. Implement
```bash
$ sdd build
→ Implementing TASK-001: Auth service...
→ Running tests... ✓
→ Code review... ✓
→ Implementing TASK-002: Unit tests...
...
✓ 12/12 tasks completed
```

### 6. Finish
```bash
$ sdd finish
→ Running final validation...
→ All tests pass ✓
→ Coverage: 87% ✓
→ Security scan: ✓
✓ Feature archived to sdd/features/001-user-auth/
```

---

## 🎯 Why SDD Kit?

### For Developers
- ✅ **Structure**: Clear phases and expectations
- ✅ **Quality**: Automated gates prevent bugs
- ✅ **Speed**: AI-assisted implementation
- ✅ **Flexibility**: Express/Standard/Expert modes
- ✅ **Traceability**: Specs → Tasks → Code

### For Teams
- ✅ **Consistency**: Everyone follows same process
- ✅ **Onboarding**: New members learn quickly
- ✅ **Documentation**: Specs are the documentation
- ✅ **Reviews**: Easier to review with specs
- ✅ **Retrospectives**: Data-driven improvements

### For Organizations
- ✅ **Predictability**: Better estimations
- ✅ **Quality**: Fewer bugs in production
- ✅ **Scalability**: Works for 1-100 teams
- ✅ **Audit**: Complete history of decisions
- ✅ **Open Source**: No vendor lock-in

---

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Ways to Contribute
- 🐛 Report bugs
- 💡 Suggest features
- 📝 Improve documentation
- 🔧 Submit pull requests
- 🎨 Create templates
- 🔌 Build adapters
- 🌍 Add translations

---

## 📊 Roadmap

### Phase 1: MVP (Weeks 1-4) ✅ Planning Complete
- [x] Core commands
- [x] Templates
- [x] Claude Code skills
- [ ] Basic validation

### Phase 2: Enhanced (Weeks 5-8)
- [ ] All 13 skills implemented
- [ ] Context management
- [ ] Consistency validation
- [ ] Backlog management

### Phase 3: Integrations (Weeks 9-10)
- [ ] GitHub adapter
- [ ] GitLab adapter
- [ ] Generic webhook
- [ ] Test runners

### Phase 4: Launch (Weeks 11-12)
- [ ] Complete documentation
- [ ] Example projects
- [ ] Video tutorials
- [ ] Public launch

See [ROADMAP.md](ROADMAP.md) for detailed timeline.

---

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgments

**Inspired by**: [meli-sdd-kit](https://github.com/mercadolibre/fury-meli-sdd-kit) from MercadoLibre

Thank you to the Meli team for pioneering spec-driven development with AI. This framework adapts those principles for universal use.

---

## 📞 Community

- **GitHub**: [github.com/sdd-kit/sdd-kit](https://github.com/sdd-kit/sdd-kit)
- **Discussions**: [github.com/sdd-kit/sdd-kit/discussions](https://github.com/sdd-kit/sdd-kit/discussions)
- **Issues**: [github.com/sdd-kit/sdd-kit/issues](https://github.com/sdd-kit/sdd-kit/issues)
- **Discord**: Coming soon
- **Twitter**: Coming soon

---

## ⭐ Show Your Support

If you find SDD Kit useful, please consider:
- ⭐ Starring this repository
- 🐛 Reporting bugs
- 💡 Suggesting features
- 🤝 Contributing code
- 📢 Sharing with others

---

**Built with ❤️ by the community, for the community**

**Let's make AI-assisted development predictable, structured, and enjoyable! 🚀**
