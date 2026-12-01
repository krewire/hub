# AGENTS.md — Krewire Hub

Operational guide for autonomous AI agents working inside the `krewire/hub` repository (`github.com/krewire/hub`).

## Repository Purpose

This repository is the dedicated **Port & Adapter layer** for all external third-party software in the Krewire digital SDLC ecosystem:
- Database drivers: `hub/sqlite`, `hub/postgres`, `hub/mysql`, `hub/redis`.
- Frontend compilers: `hub/svelte`, `hub/tailwind`, `hub/vue`.
- Hub kernel: `hub/plugin`, `hub/resolver`.

## Invariant Rules

1. **Port & Adapter Boundary**: All third-party dependencies required by Krewire applications (such as `modernc.org/sqlite`, `pgx`, `mysql`, `redis`) must live here and never in `krewire` foundational monorepo.
2. **Pure Multi-Module Monorepo**: Each adapter is an independent Go module in its own subfolder with its own `go.mod`. Never add a `go.mod` to the repository root. `go.work` links the 9 local modules with `../krewire/{errs,orm,version}`.
3. **Pure-Go Compliance**: All adapters must compile with `CGO_ENABLED=0`.
4. **English Language**: All code, docstrings, and commit messages must be strictly in English. If the human communicates in Indonesian or another language, reply in their language in chat while keeping stored artifacts in English.

## Quality Gates

Run all 4 quality gates prior to finishing work:
```bash
gofmt -l .
go vet ./...
go test ./...
CGO_ENABLED=0 go build ./...
```


---

## Krewire MCP (AI-Native Engineering)

All AI coding agents and contributors should use **Krewire MCP** to ground architectural decisions, `.kiw` UI usage, migrations, and documentation lookups in the authoritative ecosystem state:

- **Architecture & Layering**: `get_ecosystem()`, `get_architecture_rules()`, `check_layering_rule(from, to)`
- **Documentation**: `search_docs(query, locale, limit)`, `get_doc(path, locale)`, `list_docs(locale)`
- **UI Components**: `list_components(category)`, `get_component(name)`
- **CLI & Scaffolding**: `get_cli_commands()`, `generate_migration(table_name, migration_name)`, `scaffold_project_config(template, name)`

### Setup & Installation

#### Option A: Remote MCP Server (Recommended)
Connect any MCP-compatible client (Antigravity, Cursor `.cursor/mcp.json`, Claude Desktop `claude_desktop_config.json`) to `https://krewire.com/mcp/sse`:

```json
{
  "mcpServers": {
    "krewire": {
      "url": "https://krewire.com/mcp/sse"
    }
  }
}
```

#### Option B: Local Workspace MCP (`krew mcp --stdio`)
Install `krew` (`curl -fsSL https://krewire.com/scripts/install.sh | sh` or `go install github.com/krewire/krew/cli@latest`) and configure:

```json
{
  "mcpServers": {
    "krewire-local": {
      "command": "krew",
      "args": ["mcp", "--stdio"]
    }
  }
}
```

Full reference: `https://krewire.com/docs/getting-started/mcp-server`
