# Changelog

## 1.1.1

- Hardcoded `X-MCP-Features: mcp_apps_disable_form_deferral` in `mcp.json` (no optional variable that can stay empty and leave the bug).
- Added `.cursor-plugin/marketplace.json` so the repo can be imported as a team marketplace.
- Added project `.cursor/mcp.json` for desktop Agents Window.
- Documented why Cloud Agents ignore local plugin folders.

## 1.1.0

- Forked from Cursor's official `github` plugin.
- Renamed MCP server to `github-direct`.
- Targeted [cursor/plugins#1025](https://github.com/cursor/plugins/issues/1025).

## 1.0.0 — upstream baseline

- Official GitHub marketplace plugin pointing at `https://api.githubcopilot.com/mcp/`.
