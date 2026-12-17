# SiteGround

Manage your SiteGround services from Google Antigravity through SiteGround's MCP server,
`https://client-api.siteground.com/mcp`. The `deploy-nodejs` skill deploys and manages Node.js apps.

## Install

From the Antigravity Marketplace, or in the Antigravity CLI:

```
agy plugin install siteground@antigravity-plugins-partners
```

To install locally from an unpacked release archive:

```
unzip siteground-antigravity-1.1.8.zip -d siteground-antigravity && agy plugin install ./siteground-antigravity
```

The first time a tool runs, Antigravity opens SiteGround's sign-in and consent page in your browser.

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
