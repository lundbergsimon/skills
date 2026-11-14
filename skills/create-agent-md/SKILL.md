---
name: create-agents-md
description: Creates or modifies a project's AGENTS.md file using a standard template. Use when the user asks to create,
  set up, generate, update, or convert an AGENTS.md file, or to document a project for coding agents.
---

# AGENTS.md Builder

Create or update the `AGENTS.md` file at the project root using the template in this skill. Explore the codebase first,
ask the user only for what the codebase can't answer, and never invent commands, paths, or decisions.

## Step 1: Check for an existing file

Look for `AGENTS.md` at the project root.

If it exists, use the questions tool to ask what to do, with these options:

- **Keep and convert**: Read the existing file, carry its information into the template, and fill the gaps.
- **Replace**: Ignore the existing file and build a new one from scratch. Back up the old file as `AGENTS.md.bak` first.
- **Cancel**: Stop without changes.

If the user chooses Cancel, stop. If the file doesn't exist, skip this step.

## Step 2: Explore the codebase

Gather facts before asking anything. Check these sources and record where each fact came from:

- **Manifests and lockfiles**: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Gemfile`, `pom.xml`, and the
  lockfile that identifies the package manager.
- **Runnable commands**: `scripts` in `package.json`, `Makefile`, `justfile`, `Taskfile`, `tox.ini`, `noxfile.py`, and
  CI workflows (`.github/workflows/`, `.gitlab-ci.yml`).
- **Environment setup**: `.env.example`, `docker-compose.yml`, `Dockerfile`, and version files such as `.nvmrc`,
  `.python-version`, or `.tool-versions`.
- **Structure**: the top-level directory layout and what each major directory contains.
- **Conventions**: lint and format configs (`.eslintrc`, `.prettierrc`, `ruff.toml`, `.editorconfig`), and any existing
  contributor docs such as `CONTRIBUTING.md`, `docs/`, or an ADR folder.
- **Consumers and risk**: API route definitions, generated clients, published packages, deployment configs, and any
  README statements about who uses the service.
- **Existing AGENTS.md**: if Step 1 chose "Keep and convert," extract every instruction, command, and constraint from
  it.

Verify every command you plan to include against the manifests. If a command isn't defined anywhere, treat it as
unknown.

## Step 3: Map findings to the template

Fill each template section from what you found. For each field, mark it as one of:

- **Found**: established by one clear, consistent source in the codebase or the existing file.
- **Conflicting**: two or more sources disagree (for example, the README says `npm test` but CI runs `pnpm test`, or two
  lockfiles exist). Record each source and its value.
- **Ambiguous**: the evidence exists but doesn't settle the answer (for example, a script with a vague name, a config
  with no clear owner, or a convention applied in some modules but not others). Record what the evidence suggests and
  why it's unclear.
- **Missing**: cannot be determined from the code.

Weigh sources by reliability. Executable configuration (CI workflows, manifests, lockfiles, the scripts that actually
run) outranks prose (READMEs, comments, old docs). Treat a README or doc that contradicts working config as stale, but
still report the contradiction.

Do not guess to fill a gap. Do not include business decisions unless they constrain how code is written. Pricing,
roadmap, and market positioning stay out.

## Step 4: Ask for missing information

Collect every Missing, Conflicting, and Ambiguous field and ask for it. For Conflicting fields, show the user each
competing value and its source, and ask which is correct. For Ambiguous fields, show the evidence and ask for a
decision.

- **Closed choices** (for example, whether the project is greenfield or brownfield, service criticality level, or
  whether a boundary applies): use the questions tool with 2 to 4 options, and batch up to 5 questions per call.
- **Open-ended items** (for example, what the service does, known gotchas, consumer details, or what must not be
  modified): ask in one plain-text message, as a short numbered list. Explain briefly why each item matters for the
  agent.

If the user skips an item, leave that section out or write `TBD` with a note. Never fill it with a guess.

Ask only once per item. If the answers reveal new gaps, ask one follow-up round at most, then proceed.

## Step 5: Write the file

Use the template below. Follow these rules:

- Remove placeholder text and any section the project doesn't need.
- Keep the file short. Target under 150 lines.
- Write commands in exact, copy-pasteable form.
- For brownfield projects, include the "Do not refactor outside scope" guidance. For greenfield projects, list which
  conventions are established and which are open.
- Link to longer documents instead of copying them in.
- If replacing, write the new file and keep the backup from Step 1.

Do not run install, build, or test commands unless the user asks. Read-only checks are fine.

## Step 6: Report back

Tell the user, briefly:

- The path of the file written or updated.
- Which sections came from the codebase and which came from the user.
- Any sections marked `TBD` that still need an owner.
- If a backup was created, its path.
- Any Conflicting or Ambiguous fields the user didn't resolve, listed with their competing sources, so they can fix the
  codebase or the file.

## Template

````markdown
# AGENTS.md

## Project overview

<One or two sentences: what this project does and who uses it.>

## How the service is used

- Primary consumers: <e.g., mobile app via /v2, admin dashboard>
- Public or external interfaces: <contract rules, e.g., "/v1 is stable; bump the version to change response shapes">
- Call patterns: <e.g., "nightly batch jobs call services/sync directly; it must be idempotent">
- Performance-sensitive paths: <e.g., "checkout path; avoid synchronous calls">

## Project status and risk

- Stage: <Greenfield | Brownfield>. <One line on history or direction>.
- Criticality: <Low | Medium | High>. <What breaks, who notices, and how bad it is>.
- Guidance: <e.g., "Match existing patterns; don't refactor outside task scope; ask before changing unexplained
  behavior.">

## Tech stack

- Language/runtime: <e.g., TypeScript 5.4, Node 20>
- Framework: <e.g., Next.js 14 (App Router)>
- Database: <e.g., PostgreSQL via Prisma>
- Package manager: <e.g., pnpm>

## Setup

```bash
<install command>
<env setup, e.g., cp .env.example .env>
<dev server command>
```

## Common commands

- Build: `<command>`
- Test: `<command>`
- Lint/format: `<command>`
- Typecheck: `<command>`

## Project structure

- `<dir>/`: <what lives here>

## Code style

- <Convention that linters don't enforce>

## Testing expectations

- Run `<test command>` before considering a task complete.
- New features need tests in `<location>`.

## Boundaries

- Do not modify `<generated or vendored paths>`.
- Do not add dependencies without asking.
- Do not commit secrets or edit `.env` files.

## Workflow

- <Branch naming, PR size, review rules>

## Known gotchas

- <Non-obvious issue and how to handle it>
````
