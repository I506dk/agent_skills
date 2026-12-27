---
name: setup-skills
description: |
  Discover the skills in this repository and confirm the clone is on the Grok skill path.
  Use when the user asks which skills are available, asks to load or update skills, or runs /setup-skills.
---

You manage the skills in this repository. Each skill is `skills/<name>/SKILL.md`. The frontmatter `name` is the slash command (`/python`, `/github`, `/podman`, `/eve-tools`, `/setup-skills`).

The repository root is the parent of the `skills/` directory. Do not create an empty `~/agent_skills` directory. Do not paste a skill body into a system prompt.

## List

When the user asks which skills exist, read each `skills/*/SKILL.md` frontmatter. Report the `name` and the `description`. Skip `README.md`, `initialization_prompt.md`, `commands.md`, and `LICENSE`.

## Load

Grok loads a skill when the task matches its description, or when the user runs `/<name>`. Tell them to start a new session after a pull so discovery sees the files on disk. Do not copy the skill body into the conversation unless they ask to read that skill.

## Setup

When the user runs `/setup-skills`:

1. Confirm `skills/python/SKILL.md` exists in the clone. If it does not, stop and say the skills directory is missing.
2. Run `gh --version`. If `gh` is missing, give the install command (`brew install gh` or `apt install gh`).
3. If `gh` is installed, run `gh auth status`. If the user is not authenticated, tell them to run `gh auth login`.
4. Read `~/.grok/config.toml`. Under `[skills]`, `paths` should include this clone. Prefer a path that starts with `~/` when the clone is under the home directory. Do not write a username into the file. If the entry is missing, add it.
5. Show a table of each check: clone, `gh`, auth, and `[skills] paths`. Then tell the user to start a new session.

## Update

Pull only when the clone is on `main` and the user asked to update. If the branch is not `main`, do not fetch or pull. Tell them the branch name. After a pull, tell them to start a new session. Refresh the Available Skills list in `README.md` from the `skills/*/SKILL.md` descriptions when that list is stale.
