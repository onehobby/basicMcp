# FabriX Mock MCP Server

Minimal Python MCP server for FabriX connection and tool execution tests.

## FabriX settings

- System authentication: Not used
- User authentication: Not used
- Executable File: `main.py`
- Port Number: `8080`
- Transport: Streamable HTTP

## Tools

- `echo(text: str) -> str`
- `add(a: int, b: int) -> int`
- `mock_status() -> dict`

## Local checks

```bash
python -m unittest -v
python -m py_compile main.py test_main.py
```

To run the server locally after installing dependencies:

```bash
uv run python main.py
```
