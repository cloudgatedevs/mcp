# Cloudgate Builder

Connects Codex or Claude to `https://api.cloudgate.dev/mcp` using native
streamable HTTP and OAuth, and includes the `cloudgate-build` skill.

## Full Cloudgate access

This plugin uses `/mcp` to expose all tools implemented by the Cloudgate MCP server:
workflows and databases; OpenAPI imports and Auto Proxy; test automation and sample
requests; selectors and code snippets; WebSockets and schedules; metrics and logs;
identity, API keys and security settings; and API documentation. The platform catalog
adds web apps/builds/releases/domains, app store, files and worksheets, AI agents,
support, payments, reports, maintenance, collaboration and tenant administration.

Calls run as your signed-in user in your tenant. Agent Edit, feature permissions,
subscription checks and log masking still apply. Tool availability does not grant
additional permissions. MFA enrollment/recovery, provider checkout and local desktop
actions retain their native interactive flows.

Use `discover_cloudgate_tools` to find feature operations, `get_cloudgate_tool_schema`
for their input contracts, and `execute_cloudgate_tool` to run them. Writes default
to validation without execution; apply authorized changes with `dry_run=false`.
The platform catalog requires the corresponding backend release as well as this
plugin update. If a failed write reports `mayHaveApplied=true`, inspect its state
before retrying. File transfers are bounded at 16 MiB; native limits may be lower.

## Product development

Product development starts with `get_product_build_model`: choose an API, web app or
mobile web app. New web/mobile apps are built from the available Cloudgate templates.
The assistant presents their demo links or screenshots and included features, then
waits for your template choice before creating the app. It customizes that template
in an isolated cloud workspace, opens a live preview, runs checks and prepares a release.
Mobile uses responsive web with bottom navigation.
The backend and Build runtime must include the product-development release. Linked app
identity, existing permissions and release policies remain required. Browser opening
depends on the client; preview links are the fallback. Browser checks require Playwright/Chromium.

## Database and identity coverage

The catalog includes key selector creation and restoration, native identity settings,
email configuration, users/roles, and tenant administration. Omitted identity and secret
selector credentials preserve saved values; explicit empty strings clear them.
Database creation supports SQLite, managed SQL Server, and PostgreSQL/MySQL/SQL Server
connection records. SQL uses the selected provider's dialect; MongoDB is unsupported.
Remote connection creation does not provision remote database infrastructure.

## Updating from workflow-only access

Refresh the marketplace, update the plugin, and start a new conversation so the client
reloads its MCP configuration. The installed URL must end in `/mcp`, not
`/mcp/workflow`. For a manually configured connection, change its URL too. Reconnect
and complete OAuth sign-in if prompted. Ask to list schedules or inspect metrics to
check that tools beyond workflows are available. The plugin and connection names
stay the same.

## Requirements and setup

Use a desktop MCP client supporting native HTTP and OAuth, and a Cloudgate account.
Install or update the plugin from its marketplace, start a new conversation, and ask
"List my Cloudgate projects." Complete the client's OAuth sign-in when prompted.
No Node.js installation, static callback port, or packaged bearer token is required.

## Updating from the bridge version

Refresh the marketplace and reinstall/update the plugin. Start a new conversation so
its MCP configuration is reloaded. The installed `.mcp.json` should contain `type: http`
and the Cloudgate URL, with no `npx` command. Authorize through the client's connection
settings if requested; old `mcp-remote` credentials are not the native client's login.

## Troubleshooting

Both discovery documents must advertise the exact same issuer, including its trailing
slash: `https://api.cloudgate.dev/`. If tools do not load, inspect the client's MCP
startup error. Do not put account tokens in this repository or disable issuer checks.
