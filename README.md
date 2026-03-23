# Auto README - Claude Skill

> **Your project deserves a README as good as your code.** Generate stunning documentation in seconds.

[![Claude Skill](https://img.shields.io/badge/Claude-Skill-blueviolet?style=for-the-badge)](https://github.com/glebrati-cloud/auto-readme)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Stars](https://img.shields.io/github/stars/glebrati-cloud/auto-readme?style=for-the-badge)](https://github.com/glebrati-cloud/auto-readme/stargazers)

---

## The Problem

You have built something amazing. But your README looks like this:

```markdown
# my-project

TODO: add description

## Install

npm install

## Usage

TODO
```

Sound familiar? **80% of GitHub projects have incomplete READMEs.** And a bad README means your project gets ignored -- no matter how good the code is.

---

## The Solution

Auto README analyzes your **entire codebase** and generates a professional, comprehensive README that makes people want to star your project.

```
You:    "Generate a README for this project"
Claude: *analyzes 47 files, identifies 12 features, detects React+TypeScript+Prisma stack*
Claude: Here is your README
```

### What it actually does:

```
+------------------------------------------+
|           YOUR CODEBASE                   |
|                                           |
|  package.json  src/  tests/  .env.example |
|  Dockerfile    routes/  components/       |
+--------------------+---------------------+
                     |
                     v
+------------------------------------------+
|         AUTO README ANALYSIS              |
|                                           |
|  * Project identity and metadata          |
|  * Architecture and tech stack            |
|  * Features and API surface               |
|  * Build/test/deploy workflow             |
|  * Environment and config requirements    |
+--------------------+---------------------+
                     |
                     v
+------------------------------------------+
|      BEAUTIFUL README.md                  |
|                                           |
|  - Compelling hook and badges             |
|  - Quick start (< 60 seconds)            |
|  - Feature highlights                     |
|  - Installation for every package mgr     |
|  - Usage examples (copy-pasteable!)       |
|  - API/CLI reference                      |
|  - Project structure                      |
|  - Contributing guide                     |
+------------------------------------------+
```

---

## Before / After

### Before (typical project)
```markdown
# my-api

A REST API.

## Setup
Run `npm install` then `npm start`.
```

### After (auto-generated)
```markdown
# My API

> Fast, type-safe REST API for managing user workflows.
> Built with Express + TypeScript + Prisma.

[badges: build | version | license | coverage]

## Quick Start

git clone https://github.com/you/my-api
cd my-api
cp .env.example .env
npm install
npm run db:migrate
npm start

## Features

- **Type-safe routes** -- Full TypeScript with Zod validation
- **Auto-generated docs** -- OpenAPI/Swagger at /api/docs
- **Role-based auth** -- JWT with refresh tokens and RBAC
- **Database migrations** -- Prisma with seed data
- **Docker ready** -- One command to run everything
```

---

## What it handles

| Project Type | What Auto README Does |
|---|---|
| **CLI tools** | Command reference, flags, usage examples |
| **Libraries** | API docs, code snippets, comparison tables |
| **Web apps** | Feature showcase, tech stack, deployment guide |
| **APIs** | Endpoint reference, auth docs, curl examples |
| **Monorepos** | Overview + links to sub-package READMEs |
| **ML/Data** | Methodology, results, model performance |

---

## Installation

### Option 1: One-line install

```bash
claude skill install glebrati-cloud/auto-readme
```

### Option 2: Manual install

1. Download the `auto-readme/` folder
2. Place it in your Claude skills directory:
   - **Claude Code**: `~/.claude/skills/`
   - **Claude Desktop (Cowork)**: Your workspace under `.skills/skills/`
3. Restart Claude

### Option 3: Just use the SKILL.md

Copy [`SKILL.md`](./SKILL.md) into your skill setup. The entire skill is one file.

---

## Usage

### Generate a new README
```
"Generate a README for this project"
```

### Improve an existing README
```
"My README is outdated, refresh it"
```

### Specific style
```
"Write a README focused on the API documentation"
"Make a README that would get stars on GitHub"
"Create a beginner-friendly README for this library"
```

---

## The Auto README Checklist

Every generated README is checked against these criteria:

- [ ] **Hook**: Does the first paragraph make you want to keep reading?
- [ ] **Visual**: Is there a screenshot, GIF, or code snippet above the fold?
- [ ] **Quick Start**: Can someone go from zero to working in under 60 seconds?
- [ ] **Examples**: Are all code examples copy-pasteable and correct?
- [ ] **Features**: Is the feature list compelling, not just descriptive?
- [ ] **No filler**: Does every section earn its place?
- [ ] **Polish**: Consistent formatting, proper syntax highlighting?

---

## Why this exists

Great projects with terrible documentation get ignored. A project with amazing code but a bad README is like a restaurant with incredible food but no sign on the door -- nobody will ever find out how good it is.

Auto README fixes that.

---

## Contributing

PRs welcome! Some ideas:

- **README templates** for new project types (mobile apps, Chrome extensions)
- **Language-specific analysis** -- better detection for Go, Rust, Python idioms
- **Badge intelligence** -- auto-detect which CI/CD and registries to link

---

## License

MIT -- do whatever you want with it.

---

<p align="center">
  <b>Built by <a href="https://github.com/glebrati-cloud">Gabriel Lebrati</a></b><br>
  <sub>Because every project deserves a great README</sub>
</p>
