# Copilot Studio skills for Claude Code

> **Status: early preview (v0.1.0), still in testing.** The skill is built from Microsoft's documentation but hasn't been fully tested against live Copilot Studio agents yet. Try it in a dev environment first, and please open an issue if something doesn't match the product.

A Claude Code plugin that helps you build Microsoft Copilot Studio agents as code. Clone an
agent to local files, let Claude edit its instructions, topics and tools, review the diff,
then push it back to Copilot Studio.

## What the `copilot-studio-agent` skill does

- **Sets up a local workspace** with `pac copilot clone / pull / push / pack`, the
  Copilot Studio CLI (`msagent`, preview) or the VS Code extension.
- **Writes agent instructions and descriptions** that generative orchestration picks up
  reliably: exact `/Tool Name` references, non-overlapping descriptions, a fallback.
- **Adds and fixes topics in YAML**: questions, Power Fx conditions, HTTP requests and
  custom knowledge sources, copying the schema from your agent's own files instead of
  guessing.
- **Wires up tools**: agent flows (including async responses), connectors, REST APIs and
  MCP servers with API key or OAuth 2.0.
- **Moves agents between environments** with a checklist of what solutions carry and what
  you have to set by hand afterwards.

It asks before anything that changes a live agent (`push`, `publish`).

## Install

```bash
claude plugin marketplace add https://github.com/AlbertChong123456/copilot-studio-skills.git
claude plugin install copilot-studio@copilot-studio-skills
```

Then, in a folder containing a cloned agent, ask Claude things like:

- "Clone the Contoso Support agent from my dev environment."
- "Add a topic that asks for an order number and looks it up with /Get Order Status."
- "Our agent keeps calling the wrong tool. Review the descriptions."
- "What do I need to set up after importing this agent into production?"

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code)
- [Power Platform CLI](https://learn.microsoft.com/power-platform/developer/cli/introduction)
  signed in with `pac auth create`, or the Copilot Studio VS Code extension
- A Copilot Studio environment where you can edit agents

## Layout

```text
.claude-plugin/marketplace.json
plugins/copilot-studio/
  .claude-plugin/plugin.json
  skills/copilot-studio-agent/
    SKILL.md
    references/
      workspace-sync.md   clone, pull, push, pack, msagent
      instructions.md     instructions and descriptions
      topics-yaml.md      topic YAML patterns
      tools.md            agent flows, MCP, connectors, knowledge limits
      alm.md              solutions and environment checklist
```

## Sources

Built from Microsoft Learn documentation for Copilot Studio and the Power Platform CLI
(December 2026). Copilot Studio changes often; if something here disagrees with the
product, trust the product and open an issue.

## Licence

MIT. Not affiliated with Microsoft or Anthropic.
