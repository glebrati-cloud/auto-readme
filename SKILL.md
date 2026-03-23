---
name: auto-readme
description: >
  Automatically generate beautiful, comprehensive README.md files by analyzing a codebase.
  Use this skill whenever the user asks to create, generate, write, or improve a README for
  their project. Also trigger when the user says things like "document this project",
  "make a README", "this repo needs a README", "write project documentation", or asks
  Claude to explain what a project does and could benefit from a generated README.
  Works for any language, any framework, any project size. Even if the user just says
  "README" or "docs", this skill should activate. Also useful when the user has an
  existing README that is outdated, incomplete, or poorly structured and wants it refreshed.
---

# Auto README

Generate stunning, comprehensive README.md files by deeply analyzing a project's codebase.
Not a template filler -- an intelligent documentation generator that understands what your
project actually does.

## Core Philosophy

A great README is the difference between a project with 10 stars and one with 10,000.
It is the first thing people see, and most of them will never look at your code.
The README IS your project's first impression, sales pitch, and documentation -- all in one.

This skill generates READMEs that make people want to star, clone, and contribute.

## Workflow

### Step 1: Deep Codebase Analysis

Before writing anything, analyze the project thoroughly. Read files in this order:

**1. Project Identity**
- `package.json`, `Cargo.toml`, `pyproject.toml`, `go.mod`, `pom.xml`, `*.csproj`
  -> name, description, version, dependencies, scripts
- `LICENSE` -> license type
- Existing `README.md` -> what is already documented (to preserve or improve)
- `.github/` -> CI/CD setup, issue templates, contributing guides

**2. Architecture**
- Directory structure (run `find . -type f | head -100` or `ls -R`)
- Entry points (`src/index.*`, `main.*`, `app.*`, `server.*`)
- Config files (`.env.example`, `docker-compose.yml`, `Dockerfile`, `*.config.*`)
- Test setup (`test/`, `__tests__/`, `spec/`, test config files)

**3. Functionality**
- Read the main source files to understand what the project does
- Identify key features, APIs, CLI commands, or UI components
- Look at route definitions, exported functions, or public APIs
- Check for examples in `examples/`, `demo/`, or `docs/`

**4. Development Workflow**
- Build scripts and commands
- Test commands
- Linting/formatting setup
- Environment variables needed
- Database setup requirements

### Step 2: Determine README Style

Choose based on project type:

| Project Type | README Style |
|---|---|
| **CLI tool** | Focus on installation, usage examples, command reference |
| **Library/SDK** | API docs, quick start, code examples, comparison table |
| **Web app** | Screenshots, features list, deployment guide, tech stack |
| **API service** | Endpoints, authentication, request/response examples |
| **Framework/Template** | Getting started, project structure, customization guide |
| **Data/ML project** | Results, methodology, datasets, model performance |
| **Open source tool** | Contributing guide, roadmap, community links |

### Step 3: Generate the README

Follow this structure. Not every section is needed for every project -- use judgment about
what is relevant. But the order matters: hook them first, details later.

#### 3.1 -- The Hook (above the fold)

This is the most important part. Someone scrolling GitHub decides in 5 seconds whether
to keep reading. They need to immediately understand:
- **What** this project is (1 sentence)
- **Why** they should care (the problem it solves)
- **How** it looks/works (a visual)

```markdown
# Project Name

> One-line description that sells the project.

[Badges: build status, version, license, stars, downloads]

[Hero image, GIF demo, or code snippet]
```

**Badge generation**: Use shields.io badges. Include only relevant ones.

**Hero visual**: This is critical. Options by project type:
- CLI tool -> Terminal recording or code block showing usage
- Web app -> Screenshot or GIF
- Library -> Code snippet showing the simplest meaningful usage
- API -> Request/response example

#### 3.2 -- Quick Start

Get the reader from zero to "it works!" in under 60 seconds. Must be copy-pasteable:

```markdown
## Quick Start

# Install
npm install project-name

# Use
npx project-name --help
```

Rules:
- Maximum 3-5 commands
- Include expected output where helpful
- Use the simplest possible example
- Show the "happy path" -- no edge cases here

#### 3.3 -- Features

List the key features. Scannable items with brief descriptions:

```markdown
## Features

- **Feature Name** -- One sentence explaining what it does and why it matters
```

Rules:
- 4-8 features maximum (less is more)
- Lead with the most impressive/unique features
- Include comparison table if there are competing tools

#### 3.4 -- Installation and Setup

More detailed than Quick Start. Cover all installation methods and prerequisites.

#### 3.5 -- Usage / API / Documentation

The meat of the README. Format depends on project type:
- **CLI tools**: Command reference with examples
- **Libraries**: Code examples in multiple scenarios
- **Web apps**: Screenshots of key screens/features
- **APIs**: Request/response examples with curl

Rules:
- Start simple, progressively add complexity
- Every code example must be copy-pasteable and working
- Cover the 3-5 most common use cases

#### 3.6 -- Configuration (if applicable)

Table format for options and environment variables.

#### 3.7 -- Project Structure (for complex projects)

High-level directory overview, 10-15 lines max.

#### 3.8 -- Contributing

Standard fork-branch-PR workflow.

#### 3.9 -- License

Short and clear.

### Step 4: Polish

Before delivering, review the README for:

**Content quality:**
- Does the first paragraph hook the reader?
- Is every code example actually correct?
- Are there any sections that feel like filler?

**Strategic quality:**
- Would YOU star this project based on the README alone?
- Can someone go from "never heard of it" to "using it" in under 2 minutes?

## What Makes a 50K-Star README

1. **Instant visual impact** -- A screenshot, GIF, or demo that makes you go "wow"
2. **Zero-friction start** -- Copy, paste, it works. Under 30 seconds.
3. **Clear value prop** -- "This saves you X hours" or "This replaces Y tool"
4. **Social proof** -- Stars badge, "Used by" logos, testimonials
5. **Professional polish** -- Consistent formatting, no typos, good design
6. **Active maintenance signals** -- Recent commits, CI badges passing
7. **Comparison table** -- "Why this over alternatives?" answered explicitly
8. **Community warmth** -- Contributing guide, code of conduct, welcoming tone
