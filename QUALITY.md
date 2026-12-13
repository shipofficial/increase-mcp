# Quality Scorecard: Increase MCP Server

Generated 2026-12-13 21:45 IST by mcp-harness against a local mock API built from the vendor's OpenAPI spec (no vendor keys used).

**Readiness: 100.0/100**  |  Tests: **101/101 passed**  |  Tools: **22** ({'read': 15, 'write': 5, 'destructive': 2})  |  Annotation coverage: **100.0%**

| Metric | Value |
|---|---|
| Spec | Increase API 0.0.1 (openapi-3.1.0, 262 operations, sha256 `8339934abacd…`) |
| Avg tool definition size (est. tokens) | 298.7 |
| Largest tool definition (est. tokens) | 662 |
| All tool definitions (bytes) | 28238 |

## Score components
| Component | Points |
|---|---|
| tests_pass_rate (40) | 40.0 |
| annotation_coverage (15) | 15.0 |
| schema_compactness (15) | 15.0 |
| description_quality (10) | 10.0 |
| tool_count_in_10_25 (5) | 5 |
| packaging (15) | 15.0 |

## Tests by category
| Category | Passed | Failed |
|---|---|---|
| packaging | 14 | 0 |
| safety | 4 | 0 |
| schema | 24 | 0 |
| invoke | 44 | 0 |
| reliability | 8 | 0 |
| validation | 2 | 0 |
| auth | 2 | 0 |
| transport | 3 | 0 |

## All tests
| Result | Category | Test |
|---|---|---|
| PASS | packaging | pyproject.toml present |
| PASS | packaging | Dockerfile present |
| PASS | packaging | server.json present |
| PASS | packaging | .env.example present |
| PASS | packaging | README.md present |
| PASS | packaging | LICENSE present |
| PASS | packaging | mcpgen.lock.json present |
| PASS | packaging | server.json registry metadata valid |
| PASS | packaging | README has Claude Desktop snippet |
| PASS | packaging | README has Cursor snippet |
| PASS | packaging | README has Windsurf snippet |
| PASS | packaging | README has Docker snippet |
| PASS | packaging | Dockerfile runs non-root HTTP transport w/ healthcheck |
| PASS | packaging | .env.example lists all credential vars |
| PASS | safety | default mode exposes only read-only tools |
| PASS | safety | every default-mode tool has readOnlyHint=true |
| PASS | safety | ENABLE_WRITES exposes writes but not destructive |
| PASS | schema | all manifest tools listed in full mode |
| PASS | schema | tool names unique |
| PASS | schema | increase_list_accounts: name/schema/annotations/description |
| PASS | schema | increase_get_account: name/schema/annotations/description |
| PASS | schema | increase_get_account_balance: name/schema/annotations/description |
| PASS | schema | increase_list_account_numbers: name/schema/annotations/description |
| PASS | schema | increase_list_external_accounts: name/schema/annotations/description |
| PASS | schema | increase_list_entities: name/schema/annotations/description |
| PASS | schema | increase_list_transactions: name/schema/annotations/description |
| PASS | schema | increase_get_transaction: name/schema/annotations/description |
| PASS | schema | increase_list_pending_transactions: name/schema/annotations/description |
| PASS | schema | increase_list_declined_transactions: name/schema/annotations/description |
| PASS | schema | increase_list_ach_transfers: name/schema/annotations/description |
| PASS | schema | increase_get_ach_transfer: name/schema/annotations/description |
| PASS | schema | increase_list_wire_transfers: name/schema/annotations/description |
| PASS | schema | increase_list_account_transfers: name/schema/annotations/description |
| PASS | schema | increase_list_events: name/schema/annotations/description |
| PASS | schema | increase_create_account: name/schema/annotations/description |
| PASS | schema | increase_create_account_number: name/schema/annotations/description |
| PASS | schema | increase_create_external_account: name/schema/annotations/description |
| PASS | schema | increase_create_account_transfer: name/schema/annotations/description |
| PASS | schema | increase_create_ach_transfer: name/schema/annotations/description |
| PASS | schema | increase_cancel_ach_transfer: name/schema/annotations/description |
| PASS | schema | increase_close_account: name/schema/annotations/description |
| PASS | invoke | increase_list_accounts (required args) -> GET /accounts |
| PASS | invoke | increase_list_accounts (full args) -> GET /accounts |
| PASS | invoke | increase_get_account (required args) -> GET /accounts/{account_id} |
| PASS | invoke | increase_get_account (full args) -> GET /accounts/{account_id} |
| PASS | invoke | increase_get_account_balance (required args) -> GET /accounts/{account_id}/balance |
| PASS | invoke | increase_get_account_balance (full args) -> GET /accounts/{account_id}/balance |
| PASS | invoke | increase_list_account_numbers (required args) -> GET /account_numbers |
| PASS | invoke | increase_list_account_numbers (full args) -> GET /account_numbers |
| PASS | invoke | increase_list_external_accounts (required args) -> GET /external_accounts |
| PASS | invoke | increase_list_external_accounts (full args) -> GET /external_accounts |
| PASS | invoke | increase_list_entities (required args) -> GET /entities |
| PASS | invoke | increase_list_entities (full args) -> GET /entities |
| PASS | invoke | increase_list_transactions (required args) -> GET /transactions |
| PASS | invoke | increase_list_transactions (full args) -> GET /transactions |
| PASS | invoke | increase_get_transaction (required args) -> GET /transactions/{transaction_id} |
| PASS | invoke | increase_get_transaction (full args) -> GET /transactions/{transaction_id} |
| PASS | invoke | increase_list_pending_transactions (required args) -> GET /pending_transactions |
| PASS | invoke | increase_list_pending_transactions (full args) -> GET /pending_transactions |
| PASS | invoke | increase_list_declined_transactions (required args) -> GET /declined_transactions |
| PASS | invoke | increase_list_declined_transactions (full args) -> GET /declined_transactions |
| PASS | invoke | increase_list_ach_transfers (required args) -> GET /ach_transfers |
| PASS | invoke | increase_list_ach_transfers (full args) -> GET /ach_transfers |
| PASS | invoke | increase_get_ach_transfer (required args) -> GET /ach_transfers/{ach_transfer_id} |
| PASS | invoke | increase_get_ach_transfer (full args) -> GET /ach_transfers/{ach_transfer_id} |
| PASS | invoke | increase_list_wire_transfers (required args) -> GET /wire_transfers |
| PASS | invoke | increase_list_wire_transfers (full args) -> GET /wire_transfers |
| PASS | invoke | increase_list_account_transfers (required args) -> GET /account_transfers |
| PASS | invoke | increase_list_account_transfers (full args) -> GET /account_transfers |
| PASS | invoke | increase_list_events (required args) -> GET /events |
| PASS | invoke | increase_list_events (full args) -> GET /events |
| PASS | invoke | increase_create_account (required args) -> POST /accounts |
| PASS | invoke | increase_create_account (full args) -> POST /accounts |
| PASS | invoke | increase_create_account_number (required args) -> POST /account_numbers |
| PASS | invoke | increase_create_account_number (full args) -> POST /account_numbers |
| PASS | invoke | increase_create_external_account (required args) -> POST /external_accounts |
| PASS | invoke | increase_create_external_account (full args) -> POST /external_accounts |
| PASS | invoke | increase_create_account_transfer (required args) -> POST /account_transfers |
| PASS | invoke | increase_create_account_transfer (full args) -> POST /account_transfers |
| PASS | invoke | increase_create_ach_transfer (required args) -> POST /ach_transfers |
| PASS | invoke | increase_create_ach_transfer (full args) -> POST /ach_transfers |
| PASS | invoke | increase_cancel_ach_transfer (required args) -> POST /ach_transfers/{ach_transfer_id}/cancel |
| PASS | invoke | increase_cancel_ach_transfer (full args) -> POST /ach_transfers/{ach_transfer_id}/cancel |
| PASS | invoke | increase_close_account (required args) -> POST /accounts/{account_id}/close |
| PASS | invoke | increase_close_account (full args) -> POST /accounts/{account_id}/close |
| PASS | reliability | 429 then success: retried with Retry-After, succeeds |
| PASS | reliability | 503 x2 then success: exponential backoff recovers |
| PASS | reliability | persistent 500: structured upstream_error, retryable, bounded retries |
| PASS | reliability | persistent 429: structured rate_limited error with hint |
| PASS | reliability | 404: structured not_found error, no retry |
| PASS | reliability | non-idempotent write (increase_create_account) NOT retried on 5xx (no duplicate side effects) |
| PASS | reliability | non-idempotent write retried on 429 (request was rejected) |
| PASS | reliability | slow upstream: request timeout -> structured timeout error |
| PASS | validation | missing required args rejected locally (no upstream call) |
| PASS | validation | unknown args rejected (additionalProperties=false) |
| PASS | auth | bad credentials -> auth_error naming env vars, not retried |
| PASS | auth | missing credentials -> auth_missing before any upstream call |
| PASS | safety | write tool call refused in read-only mode (no upstream call) |
| PASS | transport | HTTP /healthz responds |
| PASS | transport | HTTP /mcp without bearer token -> 401 |
| PASS | transport | Streamable HTTP: initialize + tools/list + tools/call |
