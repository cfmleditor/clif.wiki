# Integrator Documentation (LSP and MCP tooling)

This section is for people wiring clif into an **editor** (as a Language Server) or into an **AI
assistant** (as an MCP server).

| Page | What it covers |
|---|---|
| [Integrating the LSP server into your IDE](Integrating-the-LSP-server-into-your-IDE) | Launching the server; VS Code, Zed, Neovim, IntelliJ, Sublime, Emacs, Helix; daemon mode; logs and crash recovery |
| [LSP Initialization Options](LSP-Initialization-Options) | `.clif.json` and `initializationOptions`: shape, precedence, every top-level key |
| [Formatter Options](Formatter-Options) | The `formatting` block |
| [Linter Options](Linter-Options) | The `linting` and `knownIssues` blocks |
| [Other Options](Other-Options) | Workspace, mappings, resolvers, frameworks, routes, features, completions, references, … |
| [LSP Commands](LSP-Commands) | Every `workspace/executeCommand` command, with arguments and results |
| [Supported LSP editor options and default settings](Supported-LSP-editor-options-and-default-settings) | The LSP methods clif answers, and the defaults that govern them |
| [MCP Server Integration](MCP-Server-Integration) | Registering `clif mcp` with Claude, Cursor, VS Code, Zed, … |
| [Available MCP Actions](Available-MCP-Actions) | Every MCP tool, resource and prompt, with parameters |

## At a glance

| | LSP server | MCP server |
|---|---|---|
| Start command | `clif` | `clif mcp [flags]` |
| Transport | stdio, JSON-RPC 2.0 with `Content-Length` headers | stdio, newline-delimited JSON-RPC 2.0 |
| Configuration | `.clif.json` + `initializationOptions` | `.clif.json` + command-line flags |
| Writes files | Only reports a command is asked to write | Nothing (except the `--db` map with `--watch`) |
| File types | `.cfm`, `.cfc`, `.cfml`, `.cfs` | Same |

[← Home](Home)
