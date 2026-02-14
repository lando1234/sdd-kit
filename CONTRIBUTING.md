# Contributing to SDD Kit

Thank you for your interest in contributing to SDD Kit! This document provides guidelines and instructions for contributing.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Contribution Types](#contribution-types)
- [Pull Request Process](#pull-request-process)
- [Style Guidelines](#style-guidelines)

## Code of Conduct

Please be respectful and constructive in all interactions. We aim to foster an open and welcoming environment.

## How to Contribute

### Reporting Bugs

1. Check if the bug has already been reported in [Issues](https://github.com/sdd-kit/sdd-kit/issues)
2. If not, create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment details (OS, Node version, etc.)
   - Relevant logs or screenshots

### Suggesting Features

1. Check existing [Issues](https://github.com/sdd-kit/sdd-kit/issues) and [Discussions](https://github.com/sdd-kit/sdd-kit/discussions)
2. Create a new issue or discussion with:
   - Clear use case
   - Proposed solution (if any)
   - Expected behavior
   - Why this feature is valuable

### Contributing Code

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Test your changes
5. Commit with clear messages
6. Push to your fork
7. Open a Pull Request

## Development Setup

### Prerequisites

- **Bash** 4.0+ (for shell scripts)
- **Node.js** 16+ (for schema validation)
- **Git** 2.0+
- **ShellCheck** (optional, for linting)

### Setup Steps

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/sdd-kit.git
cd sdd-kit

# Install dependencies
npm install

# Validate schemas
npm run validate-schemas

# Lint shell scripts (if ShellCheck installed)
npm run lint
```

## Project Structure

```
sdd-kit/
├── commands/          # Command definitions
├── skills/            # Claude Code skills (13 skills)
├── templates/         # Spec and config templates
├── schemas/           # JSON schemas
├── standards/         # Best practices and guidelines
├── tools/             # Helper scripts and adapters
│   ├── shared/        # Shared utilities
│   └── adapters/      # Integration adapters
├── docs/              # Documentation
└── examples/          # Example projects
```

## Contribution Types

### 1. Skills

**Add or improve Claude Code skills** in `skills/`:
- Follow existing SKILL.md format
- Include clear purpose and workflow
- Add usage examples
- Update skills index if needed

### 2. Templates

**Add or improve templates** in `templates/`:
- Follow Markdown format
- Keep clear structure
- Add inline comments for guidance
- Test with real projects

### 3. Schemas

**Add or improve JSON schemas** in `schemas/`:
- Follow JSON Schema specification
- Validate with AJV
- Include examples
- Document all fields

### 4. Standards

**Add or improve standards** in `standards/`:
- Follow Markdown format
- Include examples and anti-patterns
- Be language-agnostic when possible
- Reference authoritative sources

### 5. Adapters

**Add integration adapters** in `tools/adapters/`:
- Bash scripts for integrations
- Follow naming: `{service}-adapter.sh`
- Include configuration documentation
- Test with real services

### 6. Documentation

**Improve documentation** in `docs/`:
- Clear and concise
- Include examples
- Update table of contents
- Fix typos and errors

### 7. Bug Fixes

**Fix bugs** anywhere:
- Reference issue number in commit
- Add tests if applicable
- Update documentation if needed

## Pull Request Process

### Before Submitting

1. **Test your changes**: Ensure everything works
2. **Lint your code**: Run `npm run lint` (for shell scripts)
3. **Validate schemas**: Run `npm run validate-schemas` (if you modified schemas)
4. **Update documentation**: If you changed behavior
5. **Add examples**: If you added features

### PR Guidelines

1. **Title**: Clear and descriptive
   - Good: "Add GitHub adapter for code review"
   - Bad: "Update files"

2. **Description**: Include:
   - What changed
   - Why it changed
   - How to test
   - Related issues (if any)

3. **Commits**:
   - Use clear commit messages
   - Reference issues when relevant (`Fixes #123`)
   - Keep commits focused

4. **Review**:
   - Address review comments
   - Request re-review when ready
   - Be open to feedback

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## How to Test
Steps to test these changes

## Checklist
- [ ] My code follows the project style guidelines
- [ ] I have tested my changes
- [ ] I have updated documentation
- [ ] I have added/updated tests (if applicable)

## Related Issues
Fixes #(issue number)
```

## Style Guidelines

### Shell Scripts

- Use `#!/usr/bin/env bash` shebang
- Use meaningful variable names
- Add comments for complex logic
- Use shellcheck for linting
- Handle errors gracefully
- Quote variables

### Markdown

- Use ATX headings (`#` style)
- One sentence per line (for diffs)
- Use fenced code blocks with language tags
- Keep line length reasonable (~100 chars)

### JSON Schemas

- Use JSON Schema Draft 2020-12
- Include `$schema` field
- Add descriptions for all fields
- Include examples

### Skills (SKILL.md)

Follow this structure:
```markdown
---
name: skill-name
description: One-line description
---

# Skill Title

## Purpose
What this skill does

## When to Use
Trigger conditions

## Responsibilities
What it's responsible for

## Workflow
Step-by-step process

## Tools Available
Tools this skill can use

## Examples
Usage examples
```

## Questions?

- Open a [Discussion](https://github.com/sdd-kit/sdd-kit/discussions)
- Join our Discord (coming soon)
- Check existing [Issues](https://github.com/sdd-kit/sdd-kit/issues)

## Thank You!

Your contributions make SDD Kit better for everyone. We appreciate your time and effort! 🎉
