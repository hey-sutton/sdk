# Sutton agent plugin

Agent skills for building Sutton apps with Claude Code, Cursor and Codex. The `sutton-app` skill
builds, drafts and publishes Sutton Studio and custom apps through the Sutton MCP server, and
`sutton-docs` finds the right Sutton documentation through it. The Sutton MCP server also serves
these skills itself.

## Install

- **Claude Code:** `/plugin marketplace add hey-sutton/sdk`, then `/plugin install sutton@sutton`
- **Codex:** `codex plugin marketplace add hey-sutton/sdk`, then `codex plugin add sutton@sutton`
- **Cursor:** a team admin imports this repo under **Import from Repo** in the team marketplace,
  or clone it into `~/.cursor/plugins/local/sutton`
- **Any other agent:** `npx skills add hey-sutton/sdk`

Installed copies update when the plugin version changes.

## Build an app

```bash
npx -y -p @heysutton/cli@latest sutton templates
npx -y -p @heysutton/cli@latest sutton create my-app --template hello-world
cd my-app
npm run pack        # writes app.zip
```

The SDK packages are on npm: `@heysutton/sdk`, `@heysutton/sdk-react`, `@heysutton/sdk-server`
and `@heysutton/cli`.
