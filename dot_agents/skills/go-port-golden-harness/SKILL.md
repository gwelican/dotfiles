---
name: go-port-golden-harness
description: "Port a TypeScript MCP/server app to Go with a golden-replay contract harness (capture from TS in-process, replay in Go, canonical JSON compare)"
---

# Go port golden harness

Use when porting a TypeScript server (MCP apps in `homelab-projects`) to Go and
proving behavioural parity without a live upstream.

## Setup

1. Capture the tool surface: run the TS server and save `tools/list` as
   `toolslist.json`; embed it in the Go app (`go:embed`) and serve it verbatim.
2. Capture goldens: `capture/run.mjs` imports the TS app's server module via
   `tsx` (from the TS app's `node_modules`), stubs `globalThis.fetch` with a
   fixture map, runs cases over an in-memory MCP transport, and writes
   `contract.json` = tool calls with exact TS outputs + every GraphQL response
   the stub served.
3. Case modules per tool group (`cases_<group>.mjs`) exporting
   `cases = [{tool, args, expectError?}]` and `fixtures = {Operation: data}`
   with optional override keys `"Operation|{canonical vars json}"`. An
   aggregator imports all modules; each agent/author owns exactly one case file
   and one Go group file (`api_<group>.go`, `tools_<group>.go`).
4. Go harness (`main.go` in the tests dir): build the Go app to a
   pid-unique binary, serve `contract.json` fixtures on a loopback stub
   (`HYDRAWISE_API_BASE`-style env seam in the app), open a real HTTP MCP
   session, compare tool results as canonical JSON (sorted keys, integral
   floats). Accept a `HYDRAWISE_CONTRACT` env override so groups run
   independently, and keep a coverage case that fails when any tool has no
   golden case.

## Verification traps

- The stub's miss message ("no fixture for op vars") is identical in capture
  and harness, so a missing fixture yields a passing case that never exercised
  the API. **The capture must exit 0 with zero unexpected errors**; treat
  `expectError` mismatches as fixture bugs, not product behaviour.
- Shared fixture keys collide in the aggregator (`Object.assign` order wins).
  Give every group distinct controller/zone/program ids.
- Volatile values (e.g. `captured_at`) can never match live clocks: strip the
  key in the harness compare for that tool only, do not add a clock env to the
  app.
- Validation errors must propagate as JSON-RPC (e.g. `-32602`), not as tool
  results: keep the SDK-style split (validation → transport error, API/
  domain error → `isError` tool result).
- Serializers must pass ids through as-is and emit `[]` for empty lists
  (TS `nonNull`), not Go `nil`.

## Checks

`go vet ./...`, `gofmt -l`, harness `== harness: 0 fails`, `prek run --files
<staged>`. Add a `.gitleaks.toml` allowlist regex for public client constants
mirrored from the TS app. Build the harness binary path per PID so parallel
group runs do not collide.
