# Increase MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-shipofficial-increase-mcp-be5e2fa6/badge.svg)](https://www.tensorblock.co/mcp/servers/github-shipofficial-increase-mcp-be5e2fa6)
[![shipofficial/increase-mcp MCP server](https://glama.ai/mcp/servers/shipofficial/increase-mcp/badges/score.svg)](https://glama.ai/mcp/servers/shipofficial/increase-mcp)

> Unofficial demo server. Not affiliated with or endorsed by Increase.

Curated [Model Context Protocol](https://modelcontextprotocol.io) server for the Increase API: **22 task-level tools** (from 262 raw API operations), compact schemas, safety annotations on every tool, retries with backoff, and structured errors an agent can act on.

**Safe by default:** the server starts read-only. Set `INCREASE_ENABLE_WRITES=1` to expose write tools, and additionally `INCREASE_ENABLE_DESTRUCTIVE=1` for destructive ones.

## Tools
| Tool | Tier | What it does |
|---|---|---|
| `increase_list_accounts` | read | List bank accounts, optionally filtered by entity, program or status (open or closed) |
| `increase_get_account` | read | Get one bank account by id (name, status, currency, entity, interest settings). |
| `increase_get_account_balance` | read | Get the current and available balance of one account in cents, optionally as of a past tim |
| `increase_list_account_numbers` | read | List account and routing number pairs, optionally for one account or status. |
| `increase_list_external_accounts` | read | List saved external (counterparty) bank accounts used as transfer destinations, optionally |
| `increase_list_entities` | read | List legal entities (people and companies) that own accounts, filtered by status or valida |
| `increase_list_transactions` | read | List posted transactions, newest first |
| `increase_get_transaction` | read | Get one posted transaction with its amount, description, category and source object. |
| `increase_list_pending_transactions` | read | List pending transactions (holds that reduce available balance but have not posted), optio |
| `increase_list_declined_transactions` | read | List declined transactions (failed card authorizations, rejected ACH debits) with the decl |
| `increase_list_ach_transfers` | read | List outbound ACH transfers filtered by account, external account, status or creation time |
| `increase_get_ach_transfer` | read | Get one outbound ACH transfer with its status, amount, destination and settlement/return d |
| `increase_list_wire_transfers` | read | List outbound domestic wire transfers filtered by account, external account, status or cre |
| `increase_list_account_transfers` | read | List internal transfers between Increase accounts (book transfers), filtered by account or |
| `increase_list_events` | read | List API events (such as a transfer being created or settled), filterable by category or r |
| `increase_create_account` | write | Open a new bank account for an entity |
| `increase_create_account_number` | write | Create a new account and routing number pair on an account, for example to give a payer a  |
| `increase_create_external_account` | write | Save an external bank account (routing and account number) as a reusable transfer destinat |
| `increase_create_account_transfer` | write | Move money between two Increase accounts instantly |
| `increase_create_ach_transfer` | write | Send an outbound ACH transfer (credit if amount is positive, debit if negative) to an exte |
| `increase_cancel_ach_transfer` | destructive | Cancel an ACH transfer that is still pending approval or not yet submitted to the network |
| `increase_close_account` | destructive | Permanently close a bank account |

## Install

### Claude Desktop
Add to `claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "increase-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/increase-mcp",
        "increase-mcp"
      ],
      "env": {
        "INCREASE_API_KEY": "..."
      }
    }
  }
}
```

### Cursor
Add to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):
```json
{
  "mcpServers": {
    "increase-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/increase-mcp",
        "increase-mcp"
      ],
      "env": {
        "INCREASE_API_KEY": "..."
      }
    }
  }
}
```

### Windsurf
Add to `~/.codeium/windsurf/mcp_config.json`:
```json
{
  "mcpServers": {
    "increase-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/shipofficial/increase-mcp",
        "increase-mcp"
      ],
      "env": {
        "INCREASE_API_KEY": "..."
      }
    }
  }
}
```

### Remote (Streamable HTTP) / Docker
```bash
docker build -t increase-mcp . && docker run -p 8000:8000 --env-file .env increase-mcp
# MCP endpoint: http://localhost:8000/mcp   health: /healthz
```
Or locally: `increase-mcp --transport http --port 8000`.

## Configuration
| Variable | Purpose |
|---|---|
| `INCREASE_API_KEY` | bearer credential |
| `INCREASE_BASE_URL` | Override API base URL (default https://api.increase.com) |
| `INCREASE_ENABLE_WRITES` | 1 = expose write tools (default 0: read-only) |
| `INCREASE_ENABLE_DESTRUCTIVE` | 1 = also expose destructive tools (requires ENABLE_WRITES=1) |
| `INCREASE_TIMEOUT_S` | Upstream request timeout seconds (default 30) |
| `INCREASE_MAX_RETRIES` | Retries on 429/5xx with exponential backoff (default 3) |
| `INCREASE_RATE_LIMIT_RPS` | Client-side rate limit (default off) |
| `INCREASE_HTTP_BEARER_TOKEN` | HTTP mode: require this bearer token from MCP clients |
| `INCREASE_CREDENTIAL_PASSTHROUGH` | HTTP mode: 1 = read upstream creds per request from X-Upstream-<ENV-NAME> headers |

## Reliability
- Exponential backoff with jitter on 429/5xx, honoring `Retry-After`; non-idempotent writes are only retried on 429.
- Request timeouts, optional client-side rate limit, response pruning (nulls removed, long lists capped, size limit).
- Errors are returned as JSON: `{"error": {"type", "message", "status", "hint", "retryable"}}`.

## Provenance
Generated by mcpgen 0.1.0 from spec `Increase API` v0.0.1 (sha256 `8339934abacd…`). See `QUALITY.md` for the latest test scorecard.

## Development and tests

```bash
pip install -e . pytest pyyaml
pytest -q tests                                   # smoke test
PYTHONPATH=. python harness/run.py --server-dir . --spec spec/openapi.json --out reports   # full mock-API harness + scorecard
```

The harness starts a local mock API generated from the pinned OpenAPI spec snapshot in `spec/`, drives this server over
stdio and Streamable HTTP, invokes every tool, and checks safety, schema and packaging rules. It uses no vendor keys.
`harness/`, `mcpgen/` and `monitor/specdiff.py` are the ShipOfficial toolchain (see https://github.com/shipofficial/mcpgen).
CI (`.github/workflows/ci.yml`) runs the same checks on Python 3.11-3.13.

## Glama listing

This server is listed on Glama: [shipofficial/increase-mcp on Glama](https://glama.ai/mcp/servers/shipofficial/increase-mcp). The listing shows the server's tools and its Glama quality score, and lets you test the server online with [MCP Inspector](https://glama.ai/mcp/inspector). The hosted remote endpoint is listed as a Glama connector: [dev.shipofficial/increase](https://glama.ai/mcp/connectors/dev.shipofficial/increase).

## Maintainer
Maintained by [ShipOfficial](https://shipofficial.dev) · repository: https://github.com/shipofficial/increase-mcp · registry name: `dev.shipofficial/increase` · hosted endpoint: `https://mcp.shipofficial.dev/increase/mcp`

