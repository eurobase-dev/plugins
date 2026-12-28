# Eurobase for Codex and Claude Code

Put your app online from your agent. It creates a project on Eurobase, a European cloud,
deploys a GitHub repository you've connected, follows the deployment and reads the logs
when something fails.

The plugin connects your agent to Eurobase's remote MCP server at
`https://api.eurobase.dev/mcp` with OAuth. It contains only that connection: no local
server, hook, script, bundled credential or permission bypass. Eurobase decides what the
agent may do.

## Before you start

Create a [Eurobase account](https://eurobase.dev/signup), connect your GitHub repository
under Git in Eurobase and push the branch you want to deploy.

## Install

Codex:

```sh
codex plugin marketplace add eurobase-dev/plugins
codex plugin add eurobase@eurobase
```

Claude Code:

```sh
claude plugin marketplace add eurobase-dev/plugins
claude plugin install eurobase@eurobase
```

Start a new session and sign in to the `eurobase` server when the agent asks
(Claude Code: `/mcp`). Eurobase opens in your browser: choose All projects (your
selected workspaces, including projects added later) or Selected projects, then review
each permission. Where available, choose Read or Write. Write-only permissions can be
turned Off.

Prefer a direct connection without the plugin? See
[eurobase.dev/docs/agents](https://eurobase.dev/docs/agents). Use either the plugin or a
direct connection, not both, so the agent does not see duplicate tools.

## Use

- "Deploy this repository on Eurobase." The agent creates the project, starts the first
  deployment and follows its status. Open the URL to check that your app responds. Add
  secret values in the Eurobase dashboard, not in the chat.
- "Show the latest deployment of my project and explain its failure from the logs."
- "Publish this function in my Eurobase project." With Functions write access the agent
  creates or updates an HTTP Function and publishes its code; send the complete source and
  keep secret values out of it.

Changes need the matching permission at Write and take effect directly. Creating a project
needs Projects and Deployments at Write, in a workspace you own. With the matching Write
permission, the agent can also delete sandboxes, disposable databases and their data,
public environment variables, cached content and the Functions it created for you. It
cannot delete projects or your other Functions. Account identity also lets it send feedback
to Eurobase in your name. Never paste tokens, cookies or secrets into a prompt or into
`.mcp.json`.

## Revoke

Revoke access in Eurobase under Settings → Connected apps. Removing the plugin alone
does not revoke the connection.

## Help

[Support](https://eurobase.dev/docs/support) · [Privacy](https://eurobase.dev/legal/privacy) ·
[Terms](https://eurobase.dev/legal/terms)
