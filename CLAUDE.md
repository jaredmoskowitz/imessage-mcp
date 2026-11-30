# CLAUDE.md

## What this is

A read-only, local-only MCP server for macOS that exposes iMessage data (`~/Library/Messages/chat.db`) with contact-name resolution from the macOS AddressBook. See AGENTS.md for the full rules.

## Tech stack

- Python >= 3.12, setuptools, `src/` layout. Single dependency: `mcp[cli]>=1.9.0` (FastMCP, stdio transport).
- stdlib `sqlite3` for all DB access. Tests: pytest.

## Commands

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e .           # install (also provides the `imessage-mcp` console script)
pip install pytest         # pytest is NOT declared in pyproject; install it separately
pytest                     # run tests (testpaths = tests)
python -m imessage_mcp     # run the MCP server over stdio (same as `imessage-mcp`)
```

No build, lint, formatter, or type-check config exists in the repo.

## Key paths

- `src/imessage_mcp/server.py` — FastMCP tools: `list_chats`, `get_messages`, `search_messages`.
- `src/imessage_mcp/imessage.py` — `IMessageReader` (SQLite queries, Apple-epoch helpers `_apple_ts_to_iso` / `_iso_to_apple_ts`, `parse_attributed_body`).
- `src/imessage_mcp/contacts.py` — `ContactResolver` (phone/email -> name).
- `tests/` — one file per module; builds synthetic SQLite DBs in `tmp_path`.
- `docs/superpowers/` — spec/plan for a separate "write-like-you" voice skill idea; not part of the server.

## Env vars

None. Paths are hardcoded via `Path.home()`.

## Rules and gotchas

- **Read-only**: every connection uses `sqlite3.connect(f"file:{path}?mode=ro", uri=True)`. Never add writes.
- **No network, no telemetry**, and never log message bodies, handles, or names at INFO+.
- Tests must use synthetic fixtures; never point them at the real `chat.db`.
- Tool docstrings are shown verbatim to MCP clients. Behavior change = docstring update + test in `tests/test_server.py` + README `## Tools` update. Tools return `json.dumps(..., indent=2)` strings.
- Importing `imessage_mcp.server` instantiates `ContactResolver()` at module level, which reads every `*.abcddb` under `~/Library/Application Support/AddressBook` (real contacts need Full Disk Access).
- Runtime requires Full Disk Access for the host app (terminal or Claude Desktop), otherwise SQLite reads fail with permission errors.
- The existing `.venv` is Python 3.15 and currently has no pytest installed.
- `parse_attributed_body` is a partial NSKeyedArchiver parse; add byte-level fixtures for any change.
