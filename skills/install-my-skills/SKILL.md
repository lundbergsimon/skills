---
name: install-my-skills
description: Installs or updates my skills, published in the lundbergsimon/skills repository using the npx skills CLI. Use when the user asks to install, update, upgrade, refresh, or sync these skills. Defaults to a global install or update; installs or updates in a project directory when the user names one.
---

# Install or Update Skills

Install or update every skill from `lundbergsimon/skills` with the skills CLI (`npx skills`). Requires Node.js 22.20 or later.

## 1. Determine the scope

- **No location given (default): global.** Pass `-g`. Skills go to `~/<agent>/skills/` and are available in every project.
- **User names a directory or project:** use that path as the project scope. Run the command with that directory as the working directory and omit `-g` for installs, or pass `-p` for updates.

The CLI has no flag for an arbitrary install directory. To target a location, change to it first (use the `workdir` parameter) and use project scope. If the named path does not exist, ask before creating it; never install somewhere unintended.

## 2. Install

Global:

```bash
npx skills add lundbergsimon/skills --all -g -y
```

Project (run from the target directory):

```bash
npx skills add lundbergsimon/skills --all -y
```

`--all` selects every skill and every detected agent without prompts; `-y` skips confirmations. To limit agents, replace `--all` with `--skill '*' -a <agent>`.

## 3. Update

Global:

```bash
npx skills update -g -y
```

Project (run from the target directory):

```bash
npx skills update -p -y
```

Pass skill names to update only some, for example `npx skills update -g -y <skill>`. Run `npx skills check` first to see what has updates.

## 4. Choose install vs update

- New install, or unsure whether the skills are present: run the install command. Re-running it is safe and does not duplicate skills.
- Skills already installed and the user asks to update, refresh, or sync: run the update command.
- If install reports that the skills already exist, run update instead.

## 5. Verify and report

Run `npx skills list -g` for global, or `npx skills list` in the project directory, and confirm the skills appear. Report the scope used (global or the path), the agents that received the skills, and any warnings or skipped agents.

## Notes

- Symlinks are the default install method. Add `--copy` if symlinks are unsupported on the platform.
- Do not run `npx skills update` without `-g` or `-p`; its interactive scope prompt defaults to the current project.
