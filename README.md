# Agent Skills

Collection of agent skills for various languages, tools, and tasks.

Each skill is a directory: `skills/<name>/SKILL.md`. The frontmatter `name` is the slash command. `description` is what Grok matches against the task.

## Slash commands

- `/setup-skills`: Confirm the clone, `gh`, and the skill path.
- `/python`: Python code. An existing repository keeps its own style.
- `/github`: Branches, commits, and pull requests.
- `/podman`: Podman, compose, images, and database volumes.
- `/eve-tools`: Eve Tools checkout, schema, ESI limits, Discord, and docs.

`initialization_prompt.md` connects this clone to the agent that is installed. Do not paste skill bodies into a system prompt, and do not copy the skill files.

## Install

Grok is the default. It discovers each `SKILL.md`. Add this repository to `[skills] paths`. The config file is `$GROK_HOME/config.toml` when `GROK_HOME` is set, otherwise `~/.grok/config.toml`. When the clone is under the home directory, use a `~/` path. Do not write a username into the config file.

```toml
[skills]
paths = ["~/path/to/agent_skills"]
```

When `~/.claude` already exists, symlink each `skills/<name>` directory into `~/.claude/skills/<name>`. When `~/.cursor` already exists, do the same under `~/.cursor/skills/`. Do not create those home directories, and do not replace a real directory that is already there. A different model in Grok still uses the Grok path above.

Start a new session after changing the path, adding a link, or pulling. `README.md`, `initialization_prompt.md`, `commands.md`, and `LICENSE` stay at the repository root. They are not skills.

## Available skills

- `python`: Writing, refactoring, and reviewing Python code. Follows an existing repo's style.
- `github`: Branches, commits, and pull requests. Stays on the branch the user named.
- `podman`: Podman, compose, images, and database volumes.
- `eve-tools`: Eve Tools checkout, schema, ESI limits, Discord, and docs.
- `setup-skills`: Lists skills and connects this clone to the installed agent.
