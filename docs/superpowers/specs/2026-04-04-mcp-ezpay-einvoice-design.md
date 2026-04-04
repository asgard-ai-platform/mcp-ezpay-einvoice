# MCP ezPay E-Invoice Server Design

## Overview

An MCP server that exposes Taiwan's ezPay e-invoice API as 7 AI-callable tools over stdio JSON-RPC 2.0. Built on the Asgard MCP server template with a custom connector for ezPay's AES-256-CBC encrypted form POST protocol.

## Architecture

```
stdio (JSON-RPC 2.0)
  -> mcp_server.py (entry point, side-effect import triggers tool registration)
    -> app.py (MCPServer singleton "mcp-ezpay-einvoice")
      -> tools/invoice_tools.py (7 @mcp.tool() decorated functions)
        -> connectors/ezpay_client.py (encrypted form POST helper)
          -> auth/ezpay_crypto.py (AES-256-CBC encryption + CheckCode)
            -> config/settings.py (endpoints map, env var loading)
```

## Template Cleanup

### Delete (unused template modules)
- `auth/bearer.py`, `auth/api_key.py`, `auth/oauth2.py`, `auth/none.py`
- `connectors/rest_client.py`, `connectors/rss_client.py`, `connectors/scraper_client.py`, `connectors/mqtt_client.py`, `connectors/graphql_client.py`
- `tools/sample_tools.py`

### Create
- `auth/ezpay_crypto.py`
- `connectors/ezpay_client.py`
- `tools/invoice_tools.py`

### Modify
- `app.py` -- server name to `mcp-ezpay-einvoice`
- `mcp_server.py` -- import `tools.invoice_tools`
- `config/settings.py` -- ezPay endpoints + env vars
- `.env.example`, `.mcp.json`, `pyproject.toml`
- `scripts/auth/test_connection.py`, `tests/test_all_tools.py`
- `README.md`, `README.zh-TW.md`, `CLAUDE.md`, `CHANGELOG.md`

## Components

### `auth/ezpay_crypto.py`

Two functions:

1. **`encrypt_post_data(data_dict, hash_key, hash_iv) -> str`**
   - Convert dict to URL-encoded query string via `urllib.parse.urlencode`
   - PKCS7 pad to 32-byte block size
   - AES-256-CBC encrypt using hash_key and hash_iv
   - Return hex-encoded ciphertext

2. **`generate_check_code(params_dict, hash_key, hash_iv) -> str`**
   - Takes 5 fields: InvoiceTransNo, MerchantID, MerchantOrderNo, RandomNum, TotalAmt
   - Sort keys alphabetically, build query string
   - Prepend `HashIV={hash_iv}&` and append `&HashKey={hash_key}`
   - SHA256 hash, return uppercase hex

### `connectors/ezpay_client.py`

Single function:

**`ezpay_post(endpoint_key, post_data_dict) -> dict`**
- Injects common fields: RespondType=JSON, TimeStamp, Version (per endpoint)
- Calls `encrypt_post_data()` to encrypt
- HTTP POST with form data: `MerchantID_={id}&PostData_={encrypted_hex}`
- Content-Type: `application/x-www-form-urlencoded`
- Parses JSON response
- Returns `{"status": ..., "message": ..., "result": ...}`
- Raises `EzPayAPIError` on non-SUCCESS status

### `config/settings.py`

Environment variables:
- `EZPAY_MERCHANT_ID` (required)
- `EZPAY_HASH_KEY` (required)
- `EZPAY_HASH_IV` (required)
- `EZPAY_IS_PRODUCTION` (optional, default `false`)

Endpoints map (test URLs shown):
| Key | Test URL | Version |
|-----|----------|---------|
| `invoice_issue` | `https://cinv.ezpay.com.tw/Api/invoice_issue` | 1.5 |
| `invoice_touch_issue` | `https://cinv.ezpay.com.tw/Api/invoice_touch_issue` | 1.0 |
| `invoice_invalid` | `https://cinv.ezpay.com.tw/Api/invoice_invalid` | 1.0 |
| `allowance_issue` | `https://cinv.ezpay.com.tw/Api/allowance_issue` | 1.3 |
| `allowance_touch_issue` | `https://cinv.ezpay.com.tw/Api/allowance_touch_issue` | 1.0 |
| `allowance_invalid` | `https://cinv.ezpay.com.tw/Api/allowanceInvalid` | 1.0 |
| `invoice_search` | `https://cinv.ezpay.com.tw/Api/invoice_search` | 1.3 |

Production URLs use `inv.ezpay.com.tw` instead of `cinv.ezpay.com.tw`.

### `tools/invoice_tools.py` -- 7 MCP Tools

| Tool | API | Description |
|------|-----|-------------|
| `issue_invoice` | invoice_issue | Issue B2B/B2C e-invoice with items, tax, carrier options |
| `trigger_invoice` | invoice_touch_issue | Trigger deferred/scheduled invoice for immediate issuance |
| `void_invoice` | invoice_invalid | Void an issued invoice by number with reason |
| `issue_allowance` | allowance_issue | Issue allowance (credit/refund) against an existing invoice |
| `trigger_allowance` | allowance_touch_issue | Confirm or cancel a pending allowance |
| `void_allowance` | allowance_invalid | Void a confirmed allowance with reason |
| `query_invoice` | invoice_search | Query invoice details by number+random or order+amount |

All tools:
- Use `@mcp.tool()` decorator with Pydantic `Field()` for typed parameters
- Return `dict` with the parsed API response
- Set `RespondType=JSON` automatically

## Data Flow (Issue Invoice)

```
1. User calls: issue_invoice(category="B2C", buyer_name="John", ...)
2. Tool builds post_data dict with all params
3. Connector injects: RespondType=JSON, Version=1.5, TimeStamp=int(time.time())
4. Crypto: URL-encode -> PKCS7 pad (block=32) -> AES-256-CBC -> hex
5. HTTP POST: MerchantID_={id}&PostData_={hex_ciphertext}
6. Response: {"Status":"SUCCESS","Message":"...","Result":"{json_string}"}
7. Parse Result JSON, return structured dict
```

## Error Handling

- Crypto errors: `ValueError` with descriptive message
- API errors: `EzPayAPIError(status_code, error_code, message)` custom exception
- Error codes from API spec (KEY10002, INV10003, LIB10003, etc.) passed through in response
- Tools catch exceptions and return error dicts rather than crashing

## Dependencies

```toml
[project.dependencies]
requests>=2.31.0
mcp>=1.0.0
pycryptodome>=3.20.0  # AES-256-CBC encryption
```

## Testing Strategy

1. `scripts/auth/test_connection.py` -- Validate env vars, test AES encryption round-trip, make a lightweight query API call
2. `tests/test_all_tools.py` -- E2E test each tool against the test environment
