# Contributing

Thank you for contributing to mcp-ezpay-einvoice!

## Setup

```bash
git clone https://github.com/asgard-ai-platform/mcp-ezpay-einvoice.git
cd mcp-ezpay-einvoice
uv venv && source .venv/bin/activate
uv pip install -e .
cp .env.example .env
# Edit .env with your ezPay credentials
```

## Adding a New Tool

1. **Choose module**: Add to `tools/invoice_tools.py` or create a new `tools/{domain}_tools.py`
2. **Import connector**: `from connectors.ezpay_client import ezpay_post`
3. **Write the tool**:
   ```python
   from app import mcp
   from pydantic import Field
   from connectors.ezpay_client import ezpay_post

   @mcp.tool()
   def my_new_tool(
       param: str = Field(description="What this param does"),
   ) -> dict:
       """What this tool does — shown in MCP tools/list."""
       post_data = {"SomeField": param}
       return ezpay_post("endpoint_key", post_data)
   ```
4. **Register**: If you created a new module, add `import tools.{module}  # noqa: F401` in `mcp_server.py`
5. **Test**: Add a test case in `tests/test_all_tools.py`
6. **Verify**: Run `python tests/test_all_tools.py`

## Code Conventions

- English for code, docstrings, and tool descriptions
- Use `ezpay_post()` from `connectors/ezpay_client.py` -- never call `requests` directly in tool functions
- All tools return `dict`
- Use Pydantic `Field()` for parameter descriptions
- Optional params use `Optional[type] = Field(default=None, ...)`

## Testing

All tests run against the live ezPay test API:
```bash
python scripts/auth/test_connection.py   # Validate credentials
python tests/test_all_tools.py           # Run all tool tests
```

## Pull Requests

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/add-new-tool`
3. Make your changes
4. Run tests
5. Submit a PR with a clear description
