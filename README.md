# Karybase plugin for Claude Code

Connects [Claude Code](https://code.claude.com) to your
[Karybase](https://www.karybase.com) ERP organization through Karybase's remote
MCP server.

- **Read:** inventory and stock levels, suppliers, purchase orders, projects and
  Pages, and product sales.
- **Write:** keep project documentation in Karybase. Update project fields and
  parents, create subprojects, write descriptions and Pages, and link related
  work. Changes apply at once and each returns an undo ID; ask Claude to undo a
  change and it reverses it.

Access is limited to the one organization and the permissions you approve
when you sign in.

## Install

In Claude Code:

```
/plugin marketplace add Karybase/karybase-claude-plugin
/plugin install karybase@karybase
```

Then run `/mcp`, select **karybase**, and choose **Authenticate**. Your browser
opens the Karybase sign-in page. Pick the organization to connect and approve
read and write access.

### Manual setup (no plugin)

```
claude mcp add --transport http karybase https://api.karybase.com/mcp
```

Then authenticate with `/mcp` as above. The plugin adds the Karybase workflow
skills on top of this connection.

## What's included

| Path | Purpose |
| --- | --- |
| `.claude-plugin/marketplace.json` | Marketplace catalog with the `karybase` plugin |
| `plugins/karybase/.claude-plugin/plugin.json` | Plugin manifest |
| `plugins/karybase/.mcp.json` | The `karybase` MCP server: `https://api.karybase.com/mcp`, Streamable HTTP, OAuth 2.1 with PKCE and dynamic client registration |
| `plugins/karybase/skills/` | Workflow skills: Karybase overview, inventory replenishment, purchase coverage, projects (including writing project docs) |

## Network and credentials

The plugin runs no local code. Claude Code connects to
`https://api.karybase.com/mcp` and signs in through `https://www.karybase.com`.
Access tokens expire after 15 minutes and refresh for 30 days. Scopes:
`karybase:read`, `karybase:write`, `offline_access`.

## Example prompts

- "Which Karybase inventory items are running low?"
- "Write up this change in the Runbook Page of the Docs project in Karybase."
- "Create a Karybase task under Website redesign for the auth migration and link it to the API project."

## Support

support@karybase.com · [Privacy policy](https://www.karybase.com/privacy-policy) ·
[Terms](https://www.karybase.com/terms-of-service)

This repository is published from the Karybase plugin sources; changes made
here directly are overwritten by the next release.
