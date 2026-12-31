# Upload-Post plugin for Hermes Agent

The official [Upload-Post](https://www.upload-post.com) plugin for [Hermes Agent](https://hermes-agent.nousresearch.com) and other clients that read [Agent Plugins](https://agent-plugins.org) packages. Publish, schedule and analyze posts on TikTok, Instagram, YouTube, LinkedIn, X, Facebook, Threads, Pinterest, Reddit, Bluesky, Google Business, Telegram and more, and answer comments and DMs, through Upload-Post's hosted Model Context Protocol server.

It is a portable Agent Plugins v1 package: `plugin.json`, `mcp.json` (the hosted MCP server at `https://mcp.upload-post.com/mcp`, Streamable HTTP) and one `upload-post` skill. There is no plugin code and no API key in the package: you sign in with your Upload-Post account through OAuth in the browser.

## What you need

- An Upload-Post account. The free plan works (it has a monthly upload allowance and does not include publishing to TikTok or X); sign up during the first sign-in.
- At least one social account connected to an Upload-Post profile. The skill hands you a one-click connect link if none is.

## Hermes Agent

Hermes needs MCP support; with a pip install that is the `mcp` extra (`pip install "hermes-agent[mcp]"`).

```bash
hermes plugins install upload-post          # from the Hermes plugin catalog
hermes plugins enable upload-post
```

Then add the server with OAuth and sign in:

```bash
hermes mcp add upload-post --url https://mcp.upload-post.com/mcp --auth oauth
hermes mcp test upload-post
```

Or put it in `~/.hermes/config.yaml` and run `hermes mcp login upload-post`:

```yaml
mcp_servers:
  upload-post:
    url: "https://mcp.upload-post.com/mcp"
    auth: oauth
```

The package marks the server untrusted, so Hermes asks before each Upload-Post tool call and refuses them in unattended runs (cron, gateway without a person). Approve per tool with Once, Session or Always.

Try it: *"List my Upload-Post profiles and connected accounts"* (read-only), then *"Schedule this video to TikTok and Instagram Reels tomorrow at 9am"*.

## Other agents

Any client that reads Agent Plugins packages can use this folder as is. Otherwise, add `https://mcp.upload-post.com/mcp` as a Streamable HTTP MCP server with OAuth and copy `skills/upload-post`. Plugins for Claude, Codex, Cursor, Gemini, Grok and Antigravity live in the [root of this repository](../README.md).

## Disclosure

- Every tool call goes to Upload-Post's hosted server (`mcp.upload-post.com`), which uses the Upload-Post API (`api.upload-post.com`) and acts on the signed-in user's Upload-Post account. The tool set is served by that server at runtime and is not part of this package.
- Publishing and scheduling tools post publicly to the user's connected social accounts. Other tools reply to, hide, like or delete comments, send direct messages and SMS, edit or delete posts, manage profiles, webhooks and AutoDM rules, and can buy or release phone numbers, which is charged to the user's Upload-Post account. Uploads count toward the plan's allowance.
- OAuth tokens are stored by Hermes. Access can be revoked at any time from **AI Assistants (MCP)** in the Upload-Post dashboard (https://app.upload-post.com/connected-apps).
- This package stores no credentials, reads no environment variables or local files, runs no hooks, scripts or background processes, and sends no telemetry.

## Links

- [MCP server guide](https://docs.upload-post.com/guides/mcp-server-integration)
- [API documentation](https://docs.upload-post.com)
- [Privacy policy](https://www.upload-post.com/data-and-privacy-policy/)
- [Terms of service](https://www.upload-post.com/terms-of-use/)
- [Support](https://docs.upload-post.com/resources/support/)

## License

The plugin files are licensed under the [MIT License](LICENSE). Use of the Upload-Post service is governed by Upload-Post's terms and privacy policy.
