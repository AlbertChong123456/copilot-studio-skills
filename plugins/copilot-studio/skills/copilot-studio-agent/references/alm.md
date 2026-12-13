# Moving an agent between environments

Agents live in Power Platform solutions. New agents land in the default solution, which
can't be moved; create a custom solution for anything going to test or production.

## Two approaches

- **Solutions:** add the agent and its dependencies to a custom unmanaged solution in dev,
  export it as managed, import into test and prod (manually or with pipelines).
- **Code-first:** keep the agent as files in Git (`pac copilot clone`, the VS Code
  extension or `msagent`), review changes as pull requests, then `pac copilot pack` and
  `pac solution import` into each environment.

## Before export

- [ ] The agent is in a custom solution, not only the default one.
- [ ] Flows, custom connectors, connection references and environment variables are in the
      solution. Use **Add required objects** on the agent to pull in dependencies.
- [ ] No topic name contains a period.
- [ ] Environment-specific values (URLs, site addresses, IDs) are environment variables,
      not hard-coded in topics or flows.

## Import order

1. Custom connectors.
2. Connection references.
3. The agent solution.

## After import: set these by hand in each environment

They aren't solution-aware:

- [ ] Connections that the connection references bind to
- [ ] Manual authentication settings
- [ ] Direct Line and web channel security
- [ ] Channels (Teams, Microsoft Copilot, website)
- [ ] Application Insights
- [ ] Sharing with makers and users
- [ ] Knowledge sources: re-check they show Ready (uploaded SharePoint/OneDrive sources
      aren't reprocessed on import)
- [ ] Agent icon and channel details, which may come through empty

Topic and node comments don't export.
