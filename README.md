# Cloudgate MCP

Access the full **Cloudgate MCP tool catalog** from **Claude**, **OpenAI Codex**, and
other MCP-compatible AI clients: workflows, apps, databases, files, testing, support,
payments, security, and tenant administration. The platform catalog provides feature
discovery, input schemas, and execution with the signed-in user's existing permissions.

Cloudgate runs a hosted, remote MCP server at `api.cloudgate.dev`. It speaks the standard
Model Context Protocol over streamable HTTP and authenticates each user with OAuth, so any
client that supports remote MCP servers can connect. This repo also packages the server as a
ready-to-install **Claude plugin** for convenience.

- **MCP server URL:** `https://api.cloudgate.dev/mcp`
- **Registry:** listed in the [official MCP Registry](https://registry.modelcontextprotocol.io) as `dev.cloudgate/workflow` (the existing registry identifier is retained for compatibility)

App-user SSO setup is available through the `sso` feature in the platform catalog
and the Setting Up App SSO skill. This needs the corresponding Cloudgate server
release; updating a plugin alone does not install backend operations.

## Connect

### Claude (Cowork / Desktop / Web)

1. Open **Customize → Plugins**.
2. In **Personal plugins**, click **+ → Add marketplace**.
3. Choose **Add from a repository** and enter this repo: `https://github.com/cloudgatedevs/mcp`
4. Install **cloudgate-builder** from the marketplace.
5. Start a chat and ask to list your Cloudgate controllers — you'll be sent to
   `hub.cloudgate.dev` to sign in, then the tools become available.

### Claude Code

```bash
claude plugin marketplace add cloudgatedevs/mcp
claude plugin install cloudgate-builder@cloudgate-app-templates
```

### OpenAI Codex

Add the remote server to `~/.codex/config.toml`:

```toml
[mcp_servers.cloudgate]
url = "https://api.cloudgate.dev/mcp"
```

Then authenticate:

```bash
codex mcp login cloudgate
```

### Other MCP clients

Any client that supports **remote (streamable HTTP) MCP servers** can connect directly to
`https://api.cloudgate.dev/mcp` and complete the OAuth sign-in.

The packaged plugin uses native HTTP and requires a client with remote MCP OAuth support.
It does not launch Node.js or `mcp-remote`. The previously unpinned bridge could update
independently of the plugin; version 0.10.0 drops the authorization callback issuer when
calling its SDK. Do not replace this configuration with an unpinned bridge command.

## Authentication

The Cloudgate MCP server uses OAuth 2.1 (authorization code + PKCE). Each user signs in as
themselves; every MCP call is scoped to that user's tenant and account. No tokens or secrets
are stored in this repository.

## What's in this repo

The hosted server works on its own with any MCP client. This repo additionally ships the
**cloudgate-builder** Claude plugin, which bundles the connection config plus ten
skills: a general entry point and focused workflows for apps, APIs, agents, security,
audit logs, testing, monitoring/alerts, support and technical docs. See the
[plugin guide](plugins/cloudgate-builder/README.md) for capabilities and updating
from workflow-only access.

```
.claude-plugin/marketplace.json     # Claude marketplace manifest (lists the plugins)
plugins/cloudgate-builder/          # the Claude plugin
  .claude-plugin/plugin.json        # plugin manifest
  .mcp.json                         # MCP server connection (native remote HTTP)
  README.md                         # plugin readme
  skills/*/SKILL.md                 # general entry point + ten focused skills
server.json                         # MCP Registry metadata (dev.cloudgate/workflow)
```

## License

© Cloudgate Dev LLC.
