# Eurobase for Claude

Put your app online from Claude. Create a project on Eurobase, a European cloud, deploy a
GitHub repository you've connected, follow the deployment and read the logs when something
fails.

This plugin connects Claude to the [Eurobase MCP server](https://api.eurobase.dev/mcp). It
contains only that connection and runs nothing on your computer.

## Before you start

Create a [Eurobase account](https://eurobase.dev/signup), connect your GitHub repository
under Git in Eurobase and push the branch you want to deploy.

The first time Claude uses Eurobase, sign in from your browser. Choose All projects (your
selected workspaces, including projects added later) or Selected projects, then review each
permission. Where available, choose Read or Write. Write-only permissions can be turned Off.

## Try asking

- "Deploy this repository on Eurobase." Claude creates the project, starts the first
  deployment and follows its status. Open the URL to check that your app responds.
- "Show the latest deployment of my project and explain its failure from the logs."
- "Publish this function in my Eurobase project." Claude creates or updates an HTTP Function
  and publishes its code.

## What Claude can change

Changes need the matching permission at Write. They start without a further approval and can
affect live projects. Creating a project needs Projects and Deployments at Write, in a
workspace you own. With the matching Write permission, Claude can also delete sandboxes,
disposable databases and their data, public environment variables, cached content and the
Functions it created for you through this connection. It cannot delete projects or your
other Functions. Account identity also lets it send feedback to Eurobase in your name.

Add secret values in the Eurobase dashboard, not in the chat or in a Function's code. If the
first deployment fails because a secret is missing, add it and ask Claude to deploy again.

Use either this plugin or the Eurobase connector, not both, so Claude does not see the same
tools twice.

## Revoke access

Revoke access in Eurobase under Connected apps. Removing the plugin alone does not end the
connection.

## Help

[Documentation](https://eurobase.dev/docs/agents) ·
[Support](https://eurobase.dev/docs/support) ·
[Privacy](https://eurobase.dev/legal/privacy) ·
[Terms](https://eurobase.dev/legal/terms)
