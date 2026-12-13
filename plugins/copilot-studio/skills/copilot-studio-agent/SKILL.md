---
name: copilot-studio-agent
description: Build, edit and review Microsoft Copilot Studio agents as local files. Use when the user wants to create or change a Copilot Studio agent, write agent instructions, add or fix topics (YAML), tools, agent flows, MCP servers or knowledge, sync an agent with pac copilot or the msagent CLI, or move an agent between environments. Status: in development (testing phase), not ready for production use.
---

# Copilot Studio agent

> **Status: in development, testing phase (v0.1.0). Not ready for production use.** The first time you use this skill in a conversation, tell the user once that it is still being tested, and work only in a dev or test environment unless they say otherwise.

Work on a Copilot Studio agent the way a developer works on code: clone it to files, edit
the files, review the diff, push it back, test it in Copilot Studio.

## 1. Find out what you are working with

Before changing anything, establish:

- **Harness.** Standard harness (topics, triggers, nodes, generative orchestration),
  Microsoft Copilot harness (reasoning-heavy, multi-step) or Customer Conversation harness
  (voice/chat with sub-agents). Topic YAML and agent flows below apply to the standard
  harness. If unsure, ask, or check the agent's files.
- **Workspace.** Is there a local workspace already (a folder with `agent.mcs.yaml` or
  `settings.mcs.yml`)? If not, set one up with `references/workspace-sync.md`.
- **Environment.** Which Power Platform environment (dev, test, prod) the workspace is
  connected to. Never push to a production environment without the user saying so.

## 2. Learn the shape from the agent's own files

The YAML schema evolves. Before writing a new topic, tool or setting, open an existing file
of the same kind in the workspace and copy its structure. Do not invent field names. The
Copilot Studio VS Code extension validates these files and shows problems; if the user has
it, ask them to check the Problems pane after your edits.

Typical layout of a cloned agent:

```text
agent.mcs.yaml              main agent definition
settings.mcs.yml            settings, including instructions
topics/*.mcs.yaml           conversation topics (AdaptiveDialog)
actions/*.mcs.yml           connectors and other tools
workflows/<name>/           agent flows: metadata.yaml + workflow.json
knowledge/                  knowledge sources and uploaded files
trigger/*.mcs.yaml          event triggers
connectionreferences.mcs.yml
```

## 3. Make the change

Pick the reference for the job:

| Task | Read |
| --- | --- |
| Write or tighten agent instructions, topic/tool descriptions | `references/instructions.md` |
| Add or edit a topic | `references/topics-yaml.md` |
| Add a tool: agent flow, connector, REST API, MCP server | `references/tools.md` |
| Clone, pull, push, pack, deploy | `references/workspace-sync.md` |
| Move to test/prod, release checklist | `references/alm.md` |

Rules that apply to every change:

- Keep every node `id` unique inside a topic. When you copy a node, give it a new id.
- Use the exact names of tools and variables when instructions refer to them.
- Keep secrets out of the files: no client secrets, API keys or connection strings.
  Authentication lives in connections and connection references, set per environment.
- Make one focused change at a time, so a failed push or a bad test points at one thing.

## 4. Sync and test

1. `pac copilot pull` before editing and again before pushing (three-way merge).
2. Show the user the diff (`git diff` if the workspace is in Git).
3. `pac copilot push` only after the user approves; it changes the live agent in that
   environment.
4. Ask the user to test in the Copilot Studio test panel and check the activity map: which
   topics and tools ran, in what order, with what inputs. Fix descriptions or instructions
   if the wrong one ran.
5. Publishing is a separate step (`pac copilot publish` or the Publish button). Confirm
   before publishing.

## 5. Report back

Tell the user what changed (files and behaviour), what you could not verify, and anything
they must configure in the portal because it does not travel in files (connections, channel
setup, authentication settings, sharing).
