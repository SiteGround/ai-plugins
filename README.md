# SiteGround plugin for AI coding tools

What developers install to use SiteGround from their AI coding tool. The plugin connects the tool to
SiteGround's MCP server, `https://client-api.siteground.com/mcp`, and carries skills that tell the
agent how to use it. The first, `deploy-nodejs`, deploys and manages Node.js apps.

## Layout

- `siteground/`: the plugin, one folder for every tool.
  - `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json` and `.codex-plugin/plugin.json`: its
    manifests for Claude Code, Cursor and Codex. Keep their `version` the same.
  - `.mcp.json` (Claude Code) and `mcp.json` (Cursor, which reads the name without the dot): the
    server, with `type` and `url` only. Codex reads `.mcp.json` too. Anthropic's directory refuses
    any other field in a server entry, and any server file where Claude Code doesn't read one, so
    the server with Codex's OpenAI sign-in settings is kept outside the plugin folder, in
    `codex/.mcp.json`, and goes into Codex's ZIP only.
  - `skills/`: the skills, the same for all three; so far `deploy-nodejs`.
  - `README.md`: the plugin's listing description, with what the server's tools can do (send,
    publish, change, delete). Anthropic's directory reads it, and refuses a plugin whose README
    doesn't describe tools that send or delete. Update it when the server gets such a tool.
  - No icon for now. Anthropic's directory refuses a first version with any image it can't check,
    so the icon comes in a later version, through an appeal there: `.claude-plugin/icon.png`, set
    as `icon` in Claude Code's manifest and `logo` in Cursor's. Codex's icon is kept outside the
    plugin folder, in `codex/assets/`, and added to Codex's ZIP only.
- `antigravity/`: the files specific to Google Antigravity (`plugin.json`, `mcp_config.json` and
  `README.md`), kept outside `siteground/` because Anthropic's directory refuses `mcp_config.json` and
  Antigravity's `--strict` validator warns on `.mcp.json` and `mcp.json`. Packed into Antigravity's
  ZIP with `siteground/skills`, `codex/assets` and `LICENSE`.
- `gemini-extension.json`: makes the repository a Gemini CLI extension. Gemini CLI reads it only at
  the repository's root and loads skills only from a `skills/` folder there, so it declares the
  server itself and loads the `deploy-nodejs` skill as context files. Keep its `version` the same as
  the three manifests'.
- `LICENSE`: the Apache License 2.0, also named in the three manifests. Anthropic's directory refuses a
  plugin without a license, and Cursor's marketplace lists open-source plugins only.
- `.claude-plugin/marketplace.json`, `.cursor-plugin/marketplace.json` and
  `.agents/plugins/marketplace.json`: make the repository a plugin marketplace for Claude Code,
  Cursor and Codex.

The first time the server is used, the tool opens SiteGround's sign-in and consent page in the
browser, and gets a key for this server.

## Install

### Claude Code

```
/plugin marketplace add SiteGround/ai-plugins
/plugin install siteground@siteground
```

To try a local copy: `claude --plugin-dir siteground`. Then run `/mcp`, pick `siteground`
and authenticate. The skill runs as `/siteground:deploy-nodejs`, or on its own when the user asks
for a deployment.

### Cursor

From Cursor's marketplace, once it is listed there. To try a local copy, copy `siteground/` to
`~/.cursor/plugins/local/siteground` and reload the window.

### Codex

```
codex plugin marketplace add SiteGround/ai-plugins
```

Then install SiteGround from `/plugins` and sign in when asked. A listing in Codex's plugin
directory goes through OpenAI's plugin submission.

### Gemini CLI

```
gemini extensions install https://github.com/SiteGround/ai-plugins
```

Then restart Gemini CLI and sign in with `/mcp auth siteground`. Gemini CLI's extension gallery
lists public repositories that have the `gemini-cli-extension` topic, and checks them every day.

### Antigravity

From Antigravity's marketplace (`agy plugin install siteground@antigravity-plugins-partners`), once
it is listed there. To try a local copy, unpack the release ZIP into a folder and run
`agy plugin install <folder>`.

### Without the plugin

Any MCP client can add the server by its address, for example
`claude mcp add --transport http siteground https://client-api.siteground.com/mcp`, but it then has no
skill. A chat app such as Claude.ai can add the address as a custom connector and use the read
tools; deploying needs a coding agent, since a chat can't read local files.

## Releasing

Changes reach users through a new version: Claude Code, Cursor and Codex pick up a plugin's changes
only when its `version` goes up.

1. Raise `version`, to the same value, in `siteground/.claude-plugin/plugin.json`,
   `siteground/.cursor-plugin/plugin.json`, `siteground/.codex-plugin/plugin.json`,
   `antigravity/plugin.json`, `gemini-extension.json`, and `metadata.version` in
   `.cursor-plugin/marketplace.json`.
2. Check the plugin: `claude plugin validate .` and
   `claude plugin validate siteground --profile directory`, which lists what Anthropic's directory
   would refuse.
3. Merge to `main`, tag the commit `v<version>` and publish a GitHub release from the tag.

Codex's plugin directory takes an upload instead: a ZIP of the plugin folder, with Codex's files at
its top level, made from the same version. Make it in a new temporary folder: `zip` adds to an archive
that already exists, so files removed from the plugin would stay in it.

```
dir=$(mktemp -d) && (cd siteground && zip -r "$dir/siteground-codex.zip" .codex-plugin skills) && (cd codex && zip -r "$dir/siteground-codex.zip" .mcp.json assets)
```

Its MCP server has to be in the first ZIP: OpenAI can't add one to a plugin uploaded without it.

Antigravity's release archive is built the same way and validated with `agy`:

```
dir=$(mktemp -d) && (cd antigravity && zip -r "$dir/siteground-antigravity.zip" plugin.json mcp_config.json README.md) && (cd siteground && zip -r "$dir/siteground-antigravity.zip" skills) && (cd codex && zip -r "$dir/siteground-antigravity.zip" assets) && zip -j "$dir/siteground-antigravity.zip" LICENSE && agy plugin validate --strict "$dir/siteground-antigravity.zip"
```
