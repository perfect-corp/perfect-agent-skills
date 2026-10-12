# YouCam

This is the reusable plugin package for YouCam. It contains the shared
skills and MCP registration used by supported agent hosts:

- `.claude-plugin/plugin.json` for Claude plugin metadata and skill registration
- `.mcp.json` for the remote YouCam AI Agent MCP server
- `skills/youcam-ai-agent/` for workflow instructions and error recovery
- `SETUP.md` for OAuth connection guidance

The plugin is displayed as **YouCam**. Its internal identifier remains
`youcam-ai-agent` for installation and skill namespacing.

See the [repository README](../../README.md) for installation and usage.
