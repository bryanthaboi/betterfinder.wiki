# Using the MCP server

The built-in MCP surface lets an agent discover the installed catalog, scaffold a workspace, edit contained files, validate, and request a native test session. Read the [MCPServer README](https://github.com/bryanthaboi/betterfinder/blob/main/Packages/MCPServer/README.md) for current command flags, pairing and supported operations.

The following is a configuration placeholder, not a confirmed transport contract. Replace executable and credential configuration using that README when the MCP owner finalizes it.

```json
{
  "mcpServers": {
    "betterfinder": {
      "command": "/ABSOLUTE/PATH/TO/betterfinder-mod",
      "args": ["mcp", "--stdio"]
    }
  }
}
```

Never paste pairing tokens into a prompt or command-line argument. Use the protected credential mechanism documented by the server. Stdio stdout must remain protocol-only.

Ask the agent to discover `mod_api`, scaffold with `mod_scaffold`, read/write only the paired authoring workspace, and validate the exact revision before a load request. Loading and screenshots require native approval. Inspect UI state, own-mod logs and the approved app-window screenshot; do not capture the desktop or unrelated windows.

Package only after inspecting the receipt and the intended visible behavior. Repository creation, release uploads and index PRs require explicit review of the exact external action. Agent statements such as `confirmed:true` cannot replace native approval. Tool availability and argument schemas must come from the server, not this illustrative workflow.

See [getting started](Getting-Started), [publishing](Publishing-to-the-Mod-Index) and [permissions](Permissions).
