# mcp-ezpay-einvoice

**MCP Server for Taiwan's ezPay E-Invoice API**

[![PyPI version](https://img.shields.io/pypi/v/mcp-ezpay-einvoice)](https://pypi.org/project/mcp-ezpay-einvoice/)
[![Python](https://img.shields.io/pypi/pyversions/mcp-ezpay-einvoice)](https://pypi.org/project/mcp-ezpay-einvoice/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![MCP](https://img.shields.io/badge/MCP-compatible-blue)](https://modelcontextprotocol.io/)
[![GitHub stars](https://img.shields.io/github/stars/asgard-ai-platform/mcp-ezpay-einvoice)](https://github.com/asgard-ai-platform/mcp-ezpay-einvoice/stargazers)
[![GitHub issues](https://img.shields.io/github/issues/asgard-ai-platform/mcp-ezpay-einvoice)](https://github.com/asgard-ai-platform/mcp-ezpay-einvoice/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/asgard-ai-platform/mcp-ezpay-einvoice)](https://github.com/asgard-ai-platform/mcp-ezpay-einvoice/commits/main)

[Traditional Chinese (繁體中文)](README.zh-TW.md)

---

## Overview

An MCP (Model Context Protocol) server that exposes 7 AI-callable tools for the full Taiwan e-invoice lifecycle through the [ezPay](https://www.ezpay.com.tw/) platform. Covers invoice issuance (B2B/B2C), triggering, voiding, allowances (credit notes/refunds), and querying -- all accessible to AI assistants like Claude via the standard MCP protocol.

Part of the [Asgard AI Platform](https://github.com/asgard-ai-platform) open-source ecosystem.

## Features

- **issue_invoice** -- Issue B2B (business) or B2C (individual) e-invoices with full item detail, tax types, carriers, and donation codes
- **trigger_invoice** -- Trigger deferred or scheduled invoices for immediate issuance
- **void_invoice** -- Void issued invoices within the allowed reporting period
- **issue_allowance** -- Issue allowances (credit notes / partial refunds) against existing invoices
- **trigger_allowance** -- Confirm or cancel pending allowances
- **void_allowance** -- Void confirmed allowances
- **query_invoice** -- Query invoice details by invoice number or order number
- **AES-256-CBC encryption** -- Implements the ezPay encrypted form POST protocol (URL-encode, PKCS7 pad, AES encrypt, hex encode)
- **CheckCode verification** -- SHA-256 based response validation
- **Dual environment** -- Supports both test (`cinv.ezpay.com.tw`) and production (`inv.ezpay.com.tw`) environments

## Prerequisites

- Python 3.10 or higher
- [uv](https://github.com/astral-sh/uv) (recommended) or pip
- An ezPay merchant account with API credentials (MerchantID, HashKey, HashIV)
  - Test environment: register at https://cinv.ezpay.com.tw/
  - Production environment: register at https://inv.ezpay.com.tw/

## Setup

```bash
# Clone the repository
git clone https://github.com/asgard-ai-platform/mcp-ezpay-einvoice.git
cd mcp-ezpay-einvoice

# Create virtual environment and install dependencies
uv venv && source .venv/bin/activate
uv pip install -e .

# Configure credentials
cp .env.example .env
# Edit .env with your ezPay merchant credentials

# Test connection
python scripts/auth/test_connection.py
```

## Configuration

| Environment Variable | Required | Description |
|---------------------|----------|-------------|
| `EZPAY_MERCHANT_ID` | Yes | Your ezPay merchant ID |
| `EZPAY_HASH_KEY` | Yes | AES-256 encryption key (32 chars) |
| `EZPAY_HASH_IV` | Yes | AES-CBC initialization vector (16 chars) |
| `EZPAY_IS_PRODUCTION` | No | Set to `true` for production. Defaults to `false` (test environment) |

## Usage

### Claude Desktop / Claude Code Integration

This server integrates with Claude through the `.mcp.json` configuration file included in the repository:

```json
{
  "mcpServers": {
    "ezpay-einvoice": {
      "command": "python",
      "args": ["mcp_server.py"],
      "cwd": "/path/to/mcp-ezpay-einvoice",
      "env": {
        "PYTHONPATH": "/path/to/mcp-ezpay-einvoice",
        "EZPAY_MERCHANT_ID": "your_merchant_id",
        "EZPAY_HASH_KEY": "your_hash_key",
        "EZPAY_HASH_IV": "your_hash_iv",
        "EZPAY_IS_PRODUCTION": "false"
      }
    }
  }
}
```

For Claude Desktop, add this configuration to your `claude_desktop_config.json`. For Claude Code, the `.mcp.json` file in the project root is auto-discovered.

### CLI Testing

```bash
# Validate credentials and connectivity
python scripts/auth/test_connection.py

# Run all 7 tool E2E tests
python tests/test_all_tools.py

# Start the MCP server
python mcp_server.py
```

## Real-World Usage Scenarios

### E-Commerce: Auto-Issue B2C Invoices After Checkout

After a customer completes payment, the AI assistant can automatically issue a B2C invoice with carrier information (phone barcode, citizen digital certificate, or ezPay carrier) or donate it to a charity via love code.

### B2B Invoicing: Issue Invoices with Buyer's Tax ID

For business customers, issue B2B invoices with the buyer's UBN (Unified Business Number), company name, and address. B2B invoices always include a printed copy.

### Subscription Billing: Scheduled Invoice Issuance

Use deferred (`status='0'`) or scheduled (`status='3'`) invoice mode to pre-create invoices, then trigger them at billing time. Useful for recurring subscription services.

### Refund Processing: Issue Allowances for Partial Refunds

When a customer returns an item or requests a partial refund, issue an allowance against the original invoice. Supports pending mode for approval workflows.

### Invoice Management: Query and Void Invoices

Query invoice details by invoice number or order number. Void invoices or allowances when needed, with reason tracking.

## Tools Reference

| Tool | Description | Key Parameters |
|------|-------------|----------------|
| `issue_invoice` | Issue B2B/B2C e-invoice | `category`, `buyer_name`, `tax_type`, `amt`, `total_amt`, `item_name`, `item_count`, `item_price`, `print_flag` |
| `trigger_invoice` | Trigger deferred/scheduled invoice | `invoice_trans_no`, `merchant_order_no`, `total_amt` |
| `void_invoice` | Void an issued invoice | `invoice_number`, `invalid_reason` |
| `issue_allowance` | Issue allowance (credit note) | `invoice_no`, `item_name`, `item_count`, `item_price`, `total_amt` |
| `trigger_allowance` | Confirm or cancel pending allowance | `allowance_no`, `allowance_status` (`C`=confirm, `D`=cancel) |
| `void_allowance` | Void confirmed allowance | `allowance_no`, `invalid_reason` |
| `query_invoice` | Query invoice details | `search_type` (`0`=by invoice number, `1`=by order number) |

## Error Codes Reference

Common ezPay API response status codes:

| Status | Meaning |
|--------|---------|
| `SUCCESS` | Operation completed successfully |
| `LIB10001` | Merchant ID does not exist |
| `LIB10002` | Encryption verification failed |
| `LIB10003` | Timestamp has expired |
| `INV10001` | Duplicate merchant order number |
| `INV10003` | Invoice number does not exist |
| `INV20001` | Invoice has already been voided |
| `INV20002` | Invoice void period has passed |
| `ALW10001` | Allowance amount exceeds invoice amount |
| `ALW10002` | Allowance number does not exist |

For the complete error code list, refer to the [ezPay API documentation](https://inv.ezpay.com.tw/).

## Architecture

```
stdio (JSON-RPC 2.0)
  -> mcp_server.py           Entry point, side-effect import triggers tool registration
    -> app.py                FastMCP("mcp-ezpay-einvoice") singleton
      -> tools/invoice_tools.py    7 @mcp.tool() decorated functions
        -> connectors/ezpay_client.py   Encrypted form POST connector
          -> auth/ezpay_crypto.py       AES-256-CBC encrypt + CheckCode verify
            -> config/settings.py       Endpoints, URL builder, env var config
```

```
mcp-ezpay-einvoice/
|-- app.py                          # FastMCP server singleton
|-- mcp_server.py                   # Entry point (stdio transport)
|-- config/settings.py              # API endpoints, URL builder, credentials
|-- connectors/ezpay_client.py      # Encrypted form POST connector
|-- auth/ezpay_crypto.py            # AES-256-CBC encryption, CheckCode
|-- tools/invoice_tools.py          # 7 MCP tools (invoice + allowance lifecycle)
|-- tests/test_all_tools.py         # E2E test runner
|-- scripts/auth/test_connection.py # Connection and credential validator
|-- .mcp.json                       # Claude Code auto-discovery config
`-- .env.example                    # Environment variable template
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for setup instructions and guidelines.

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Make changes and run tests
4. Submit a pull request

## License

MIT License -- see [LICENSE](LICENSE) for details.

## Part of the Asgard Ecosystem

This server is part of the Asgard AI Platform, connecting AI assistants to real-world services across e-commerce, finance, government data, and more. See the full [Asgard AI Platform](https://github.com/asgard-ai-platform).
