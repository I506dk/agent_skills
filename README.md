# Agent Skills

Collection of agent skills for various languages, tools, and tasks.

Each skill is a directory: `skills/<name>/SKILL.md`. The frontmatter `name` is the slash command. `description` is what Grok matches against the task.

## Slash commands

- `/setup-skills`: Confirm the clone, `gh`, and the skill path.
- `/python`: Python code. An existing repository keeps its own style.
- `/github`: Branches, commits, and pull requests.
- `/podman`: Podman, compose, images, and database volumes.
- `/eve-tools`: Eve Tools checkout, schema, ESI limits, Discord, and docs.

`initialization_prompt.md` finds this clone and adds it to `[skills] paths`. Do not paste skill bodies into a system prompt.

## Install

Grok discovers a skill from `SKILL.md`. Point `[skills] paths` at this repository. When the clone is under the home directory, use a `~/` path. Do not write a username into the config file.

```toml
[skills]
paths = ["~/path/to/agent_skills"]
```

Start a new session after changing the path or pulling. `README.md`, `initialization_prompt.md`, `commands.md`, and `LICENSE` stay at the repository root. They are not skills.

## Available skills

- `python`: Writing, refactoring, and reviewing Python code. Follows an existing repo's style.
- `github`: Branches, commits, and pull requests. Stays on the branch the user named.
- `podman`: Podman, compose, images, and database volumes.
- `eve-tools`: Eve Tools checkout, schema, ESI limits, Discord, and docs.
- `setup-skills`: Lists skills and checks that this clone is on the Grok skill path.
