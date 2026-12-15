# Changelog

## 0.1.1 (2026-12-15)

### Fixed
- Cap the `mcp` dependency below 2.0. mcp 2.x removed `mcp.server.fastmcp`, so fresh installs that resolved mcp 2.x failed at startup.

## 0.1.0 (2026-04-04)

- Initial release
- 7 MCP tools: issue_invoice, trigger_invoice, void_invoice, issue_allowance, trigger_allowance, void_allowance, query_invoice
- AES-256-CBC encryption for ezPay API protocol
- Support for test and production environments
- B2B and B2C invoice support
- CheckCode verification for response validation
