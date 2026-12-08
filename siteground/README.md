# SiteGround

Manage your SiteGround services from your AI coding tool through SiteGround's MCP server,
`https://client-api.siteground.com/mcp`. The `deploy-nodejs` skill deploys and manages Node.js apps.

## Install

In Claude Code:

```
/plugin marketplace add SiteGround/ai-plugins
/plugin install siteground@siteground
```

Then run `/mcp`, pick `siteground` and sign in with your SiteGround account.

## What the server's tools can do

You sign in with your SiteGround account, and every tool acts as you.

- **Send:** upload your project's source code to SiteGround to deploy it (`create_archive_upload`),
  and send the values of the environment variables you set (`set_nodejs_env_var`).
- **Publish:** create a Node.js site that is live on the internet (`create_nodejs_site`).
- **Change:** redeploy or roll back a live site, which replaces the code it runs
  (`redeploy_nodejs_project`, `rollback_nodejs_project`). Set environment variables
  (`set_nodejs_env_var`).
- **Delete:** delete a deployment or an environment variable (`delete_nodejs_deployment`,
  `delete_nodejs_env_var`).
- **Pay:** no tool spends money. For a new plan, you get a checkout link (`get_plan_checkout_link`)
  and buy in your own browser.
- **Access:** no tool changes who can access your account or sites.

The other tools only read: `list_accounts`, `list_sites`, `list_datacenters`, `list_hosting_plans`,
`list_nodejs_projects`, `list_nodejs_deployments`, `list_nodejs_env_vars` (names only, never
values), `get_nodejs_deployment_status` and `get_nodejs_runtime_errors`.

The skill asks for your confirmation before it creates, redeploys, rolls back or deletes anything, or
changes an environment variable.

Privacy policy: https://www.siteground.com/privacy.htm
