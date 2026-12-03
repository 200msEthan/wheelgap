# AI coding agents

There are three ways to give a coding agent wheelgap: the `check-wheels` skill, a Cursor rule, or the
[MCP server](mcp.md). For an agent or script that runs the command line itself, the
[agent recipe](recipes.md#using-wheelgap-from-an-agent-or-script) covers the exit codes and reading `--json`.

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

## Prevent source builds

When asked to stop dependencies from running build code at install time, run
`wheelgap lockdown uv.lock -p 3.13 -t linux-x86_64` with the project's deployment Python and platforms.
If it exits 1, don't apply the settings: tell the user which packages leave the plan incomplete and why,
with `--fix`'s way out. On exit 0, put the settings in the file named in the output. If that file is in a
parent folder, tell the user first: the settings then apply to every project under it.

When adding a dependency to a project that already sets `no-build = true`, check the updated lock with
`wheelgap uv.lock -p 3.13 -t linux-x86_64 --fail-on missing` for the same targets.
A git, path (other than a workspace member) or sdist-URL dependency isn't checked: uv refuses to build it
unless `no-binary-package` names it.
[Lockdown](cli.md#lockdown) explains exceptions for packages that still need source builds.

## Contributing with an agent

Contributing to wheelgap with an agent? See
[AGENTS.md](https://github.com/wheelgap/wheelgap/blob/main/AGENTS.md).
