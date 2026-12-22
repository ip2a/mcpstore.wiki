# mcpstore

Run MCP servers as shared local infrastructure. One daemon keeps services alive and connected. Agents come and go, services stay.

- Configure each service once. Every agent uses the same store.
- Services keep running when agents stop or crash. Health checks and recovery are built in.
- Rename tools, rewrite descriptions, or disable them before agents see them.
- Publish a scope as a plain directory (mcpfs) so shell scripts can call MCP tools.

Desktop app for Windows, macOS and Linux. Web panel and CLI included. Written in Rust. Plugin market with 93 agent adapters.

See [Screenshots](Screenshots).
