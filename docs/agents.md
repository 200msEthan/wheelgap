# AI coding agents

There are four ways to give a coding agent wheelgap: a few lines in your project's
[`AGENTS.md`](#for-your-projects-agentsmd), the `check-wheels` skill, a Cursor rule, or the
[MCP server](mcp.md). For an agent or script that runs the command line itself, the
[agent recipe](recipes.md#using-wheelgap-from-an-agent-or-script) covers the exit codes and reading `--json`.

## For your project's AGENTS.md

Most coding agents (Codex, GitHub Copilot's coding agent, Cursor, Jules, Amp, and Claude Code through a
`CLAUDE.md` that points to it) read an `AGENTS.md` in the project they work on. Paste this block into yours:
it reaches all of them, with nothing to install but [uv](https://docs.astral.sh/uv/).

```markdown
## Python dependencies: check wheels with wheelgap

When you add or upgrade a dependency, change the Python version, or change a Dockerfile's base image:

- Run `uvx wheelgap@latest --json` before the change and again after it (once the lockfile is updated), and
  compare. It takes the Python and platforms from `[tool.wheelgap]` in `pyproject.toml`; if there is no such
  table, ask which Python and platforms to check rather than running without them.
- When the Python version changes, update `python` in `[tool.wheelgap]` and run again without `-p`: a `-p`
  replaces every Python in the table rather than adding one.
- For a Docker image, run `uvx wheelgap@latest --dockerfile PATH/TO/Dockerfile --dockerfile-inputs --json`, so it
  checks what the image installs. If the image is built from another folder than the Dockerfile's (as in
  `docker build -f docker/Dockerfile .`), add `--dockerfile-context` with that folder. If it can't read the
  image, pass `-p` and `-t` too. With
  `summary.complete: false`, say the answer may miss what a `RUN` line installs.
- Don't trust the exit code alone (0 nothing fails the project's settings, 1 something does, 2 bad input): read
  `summary.with_gaps`, which counts every gap, and each package's `results`. `unknown` means it couldn't be
  checked: never report it as fine. Pass on any `wheelgap: note:` lines from stderr: they say what the answer
  doesn't cover.
- With gaps, run again with `--fix --json` and prefer the official upgrade it names (`kind: upgrade`). Ask
  before applying one that is a pre-release (`prerelease: true`) or needs uv's exclude-newer moved
  (`exclude_newer` is set).
  `gap_wheel` fixes are unofficial builds: ask before adding their index.
```

The block takes the targets from the project's [`[tool.wheelgap]`](configuration.md) table, so the agent
never has to guess `-p` and `-t`. Set it to what you ship, for example:

```toml
[tool.wheelgap]
python = ["3.13"]
targets = ["linux-x86_64", "linux-aarch64"]
```

No table yet? `uvx wheelgap@latest --suggest-targets` reads your CI and Dockerfiles and suggests one. Without
the table, change the block's command to pass `-p` and `-t` itself, as in
`uvx wheelgap@latest -p 3.13 -t linux-x86_64,linux-aarch64 --json`.

## The check-wheels skill

wheelgap ships a **`check-wheels` skill** that teaches coding agents to run it, read its JSON and suggest fixes. It
follows the open [Agent Skills](https://agentskills.io/) format.

**Claude Code** (install from the wheelgap repository as a plugin):

```text
/plugin marketplace add wheelgap/wheelgap
/plugin install wheelgap@wheelgap
```

On Claude Code 2.1.275 or later, `/plugin install wheelgap --marketplace wheelgap/wheelgap` does both in one step.

**Codex, Cursor, GitHub Copilot and others:** run `npx skills add wheelgap/wheelgap`, or copy
[`integrations/claude-code/skills/check-wheels/`](https://github.com/wheelgap/wheelgap/tree/main/integrations/claude-code/skills/check-wheels)
into your project's `.agents/skills/` folder.

## A Cursor rule

For a Cursor project rule instead, copy
[`integrations/cursor/wheelgap.mdc`](https://github.com/wheelgap/wheelgap/blob/main/integrations/cursor/wheelgap.mdc)
to `.cursor/rules/`.

## The MCP server

`wheelgap-mcp` lets any agent that speaks the [Model Context Protocol](https://modelcontextprotocol.io/) call
wheelgap as a tool, with no shell access needed:

```bash
claude mcp add wheelgap -- uvx --from wheelgap wheelgap-mcp
```

[MCP server](mcp.md) has its tools and the setup for Claude Code, Cursor, VS Code, Codex and Claude Desktop.

## Contributing with an agent

Contributing to wheelgap with an agent? See
[AGENTS.md](https://github.com/wheelgap/wheelgap/blob/main/AGENTS.md).
