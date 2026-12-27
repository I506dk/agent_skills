# Slash Commands

Skills in `skills/<name>/SKILL.md` are the slash commands. The frontmatter `name` is the command.

## /setup-skills

Confirm the clone, `gh`, GitHub auth, and the Grok `[skills] paths` entry. Link into `~/.claude/skills` or `~/.cursor/skills` only when that home already exists. The steps are in `skills/setup-skills/SKILL.md`.

## /python

Write or review Python. An existing repository keeps its own style.

## /github

Branches, commits, and pull requests. Stay on the branch the user named. Do not push `main`.

## /podman

Compose, images, and database volumes. Do not delete a volume unless the user asks.

## /eve-tools

Eve Tools checkout, schema, ESI limits, Discord, and docs.

## Update

On `main`, pull, then start a new session. Grok reads the `SKILL.md` files from disk. If the clone is on another branch, do not pull.
