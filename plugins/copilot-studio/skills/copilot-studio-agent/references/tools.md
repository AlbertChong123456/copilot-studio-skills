# Tools

Tool types on the standard harness: connectors (prebuilt or custom), REST APIs (from an
OpenAPI description), prompts, agent flows, MCP servers and computer use. Each tool needs a
clear name and description (see `references/instructions.md`); that is how the orchestrator
decides to call it.

## Agent flows

An agent flow is a Power Automate flow the agent can call.

- It must start with **When an agent calls the flow** and end with **Respond to the agent**.
- Define inputs on the trigger and outputs on the response action. Keep them small and
  typed; the connector payload limit is 5 MB (450 KB on GCC).
- Flows that run longer than two minutes need **Asynchronous response** turned on in the
  Respond to the agent action's settings (new-infrastructure environments only). Callbacks
  are fully supported in Teams; not in Microsoft Copilot or telephony.
- In an authenticated agent, a flow can run with the user's own credentials. In environments
  with customer-managed keys it can't yet: set run-only connections to specific connections.
- Add error handling inside the flow (a Scope with run-after "has failed") and return a
  clear message to the agent instead of failing silently.

After publishing the flow: Tools > Add a tool > Flow > pick it > set name, description,
how each input is filled, and what happens on completion.

## MCP servers

- Copilot Studio supports the **Streamable HTTP** transport. SSE isn't supported after
  August 2025.
- Add it with Tools > Add a tool > New tool > Model Context Protocol: server name,
  description, URL, then authentication.
- Authentication options: none, API key (header or query), or OAuth 2.0 (dynamic discovery,
  dynamic, or manual with client ID, secret, authorization URL, token URL, refresh URL,
  scopes). With manual OAuth, copy the callback URL Copilot Studio shows into the app
  registration's redirect URIs.
- Only connect servers you trust, and review their tool list regularly: the operator can
  change what the server exposes.
- An alternative is a custom connector wrapping the MCP server, created in Power Apps.

## Calling an agent from Power Automate

Standard-harness agents can be called from a cloud flow with the Microsoft Copilot Studio
connector: **Execute Agent and wait** (returns the response) or **Execute Agent** (fire and
forget). Microsoft Copilot harness agents can't be called this way; use an agent node in a
Copilot Studio workflow instead.

## Knowledge, briefly

- Up to 500 knowledge sources per agent; uploaded files up to 512 MB.
- SharePoint answers only use what the signed-in user can read. Without a Microsoft 365
  Copilot licence in the tenant, generative answers only use SharePoint files under 7 MB.
- Files with Confidential or Highly Confidential labels, or password protection, show as
  Ready but never answer.
- Azure AI Search doesn't filter by the user's permissions; check that's acceptable.
