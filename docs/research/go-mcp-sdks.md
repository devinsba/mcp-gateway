# Go MCP SDKs compared

Research for [#20](https://github.com/devinsba/mcp-gateway/issues/20). This file records facts only. Choosing an SDK is left to a later ticket.

The question: which Go MCP SDK fits a Gateway that is an MCP **server** to Clients (Streamable HTTP) and an MCP **client** to Upstreams (stdio, Streamable HTTP, legacy HTTP+SSE)?

Researched on 2026-12-02. The sources were the module source code at the latest tag, fetched from `proxy.golang.org`, plus the repos' READMEs, docs and GitHub pages. Links point at the tagged source. modelcontextprotocol.io could not be reached from the research environment, so spec claims below are cited from the SDKs' own docs, not from the spec site.

## Candidates

| SDK | Module | Latest tag (date) | Licence |
|---|---|---|---|
| Official | `github.com/modelcontextprotocol/go-sdk` | v1.9.0 (2026-11-17) | MIT for existing code, Apache-2.0 for new contributions ([LICENSE](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/LICENSE)) |
| mcp-go | `github.com/mark3labs/mcp-go` | v1.7.0 (2026-11-27) | MIT, "Copyright (c) 2024 Anthropic, PBC" ([LICENSE](https://github.com/mark3labs/mcp-go/blob/v1.7.0/LICENSE)) |
| go-mcp | `github.com/ThinkInAIXYZ/go-mcp` | v0.2.30 (2026-11-15) | MIT ([LICENSE](https://github.com/ThinkInAIXYZ/go-mcp/blob/v0.2.30/LICENSE)) |
| mcp-golang | `github.com/metoro-io/mcp-golang` | v0.16.1 (2026-02-25) | MIT ([LICENSE](https://github.com/metoro-io/mcp-golang/blob/v0.16.1/LICENSE)) |

The official SDK's README names the other three as "viable alternatives" ([README](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/README.md#acknowledgements--alternatives)). Tag dates come from `proxy.golang.org/<module>/@v/<tag>.info`.

go-mcp and mcp-golang fall short on the basics (see [Smaller SDKs](#smaller-sdks)), so most of this file covers the official SDK and mcp-go.

## Summary

| | Official go-sdk v1.9.0 | mcp-go v1.7.0 |
|---|---|---|
| Spec versions | 2026-07-28 (latest), 2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05 | Same five in code. The README still says 2025-11-25 is the latest. |
| Server transports | Streamable HTTP, legacy SSE, stdio | Streamable HTTP, legacy SSE, stdio, in-process |
| Client transports | stdio (`CommandTransport`), Streamable HTTP, legacy SSE | stdio, Streamable HTTP, legacy SSE, in-process |
| `tools/list_changed` | Sent automatically on `AddTool` or `RemoveTools`. Client callback: `ToolListChangedHandler`. | Sent on `AddTool`, `SetTools`, `DeleteTools` and per-session tool changes when `WithToolCapabilities(true)`. Client callback: `OnNotification`. |
| Raw schema passthrough (server side) | `Tool.InputSchema any` accepts `json.RawMessage` with the low-level `Server.AddTool`. Panics unless the schema has `"type":"object"`. | `Tool.RawInputSchema` / `RawOutputSchema json.RawMessage` |
| Raw schema on the client side | Decoded into `map[string]any` | Decoded into the structured `ToolInputSchema`; unknown keywords kept in `AdditionalFields` |
| Raw JSON-RPC access | `Transport.Connect` returns a `Connection` that reads and writes `jsonrpc.Message`, plus send/receive middleware | `transport.Interface.SendRequest` returns a response with `Result json.RawMessage`, plus hooks and tool middleware |
| Per-user tool lists | A `getServer(*http.Request)` callback can return a different `*Server` per session | One `MCPServer` with per-session tools (`AddSessionTools`) and `WithToolFilter` |
| Stability policy | Written semver policy, deprecation rules, v2 "rough edges" list | v1.x, but no written compatibility policy found |
| Activity | 10 minor releases from v1.0.0 (2025-09-30) to v1.9.0. Last commit on `main`: 2026-12-01. | 8 minor releases from v1.0.0 (2026-09-02) to v1.7.0. Last commit on `main`: 2026-12-01. |
| GitHub (2026-12-02) | 5.4k stars, 43 open issues, 34 open PRs | 9.3k stars, about 29 issues and 32 PRs |

## Official SDK: `modelcontextprotocol/go-sdk`

### Spec versions

- The code supports `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26` and `2024-11-05`, and treats `2026-07-28` as the latest ([mcp/shared.go#L51-L65](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/shared.go#L51-L65)).
- The README's compatibility table says v1.7.0 and later target 2026-07-28. It marks client-side OAuth for 2025-11-25 as experimental ([README](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/README.md#version-compatibility)).
- Roots, sampling and logging are deprecated as of 2026-07-28 by SEP-2577. The SDK will support them for at least twelve months (same README section).
- When a client's `protocolVersion >= 2026-07-28`, it uses the stateless `server/discover` flow and otherwise falls back to `initialize` ([mcp/client.go#L315-L400](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/client.go#L315-L400)).

### Transports

- **Server, Streamable HTTP.** `NewStreamableHTTPHandler(getServer func(*http.Request) *Server, opts)` ([mcp/streamable.go#L283-L288](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/streamable.go#L283-L288)). Options include `Stateless`, `JSONResponse`, `EventStore` (resumption), `SessionTimeout`, DNS-rebinding protection on localhost (on by default), `MaxRequestBodyBytes` and `OnRequestSummary` ([mcp/streamable.go#L146-L240](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/streamable.go#L146-L240)).
- **Server, legacy SSE.** `NewSSEHandler` ([mcp/sse.go#L78-L90](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/sse.go#L78-L90)).
- **Server, stdio.** `StdioTransport` (README example).
- **Client, stdio.** `CommandTransport{Command: exec.Command(...)}` launches the subprocess ([mcp/cmd.go#L20](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/cmd.go#L20)).
- **Client, Streamable HTTP.** `StreamableClientTransport`, with `MaxRetries` reconnects and a standalone SSE GET stream for server-initiated messages, which can be turned off ([mcp/streamable.go#L2158-L2185](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/streamable.go#L2158-L2185)).
- **Client, legacy SSE.** `SSEClientTransport`, "the SSE transport defined by the 2024-11-05 version of the spec" ([mcp/sse.go#L405-L425](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/sse.go#L405-L425)). The Streamable client does not fall back to SSE on its own; no fallback code was found in `mcp/streamable*.go`. The caller picks the transport.

### `tools/list_changed`

- `Server.AddTool` always calls `changeAndNotify(notificationToolListChanged, ...)` ([mcp/server.go#L338-L385](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/server.go#L338-L385)). `RemoveTools` does the same ([mcp/server.go#L638](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/server.go#L638)).
- The client receives it through `ClientOptions.ToolListChangedHandler` ([mcp/client.go#L179](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/client.go#L179)).
- Capabilities are inferred from what is registered before `Connect`. A server that adds tools later must set `ServerOptions.HasTools`, or clients are never told about changes ([docs/server.md, "List changed notifications"](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/docs/server.md#list-changed-notifications)). A Gateway that starts with no tools would hit this.
- The server keeps per-session `toolChangeSubscriptions` for the 2026-07-28 listen model ([mcp/server.go#L77-L83](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/server.go#L77-L83)).

### Proxying and raw JSON

- **Dynamic registration.** The low-level `Server.AddTool(t *Tool, h ToolHandler)` takes the arguments as `json.RawMessage`. The caller is responsible for validating them ([mcp/server.go#L325-L338](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/server.go#L325-L338)).
- **Schema out to Clients.** `Tool.InputSchema any` "may be set to any value that JSON-marshals to valid JSON schema (including json.RawMessage)" ([mcp/protocol.go#L2016-L2029](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/protocol.go#L2016-L2029)). `AddTool` re-marshals a non-`*jsonschema.Schema` value into a map to check it, and **panics** if `type` is not `"object"` or the schema is missing ([mcp/server.go#L342-L363](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/server.go#L342-L363)). An upstream with a malformed schema would therefore need guarding before `AddTool`.
- **Schema in from Upstreams.** "From the client, this field will hold the default JSON marshaling of the server's input schema (a map[string]any)" ([mcp/protocol.go#L2024-L2028](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/protocol.go#L2024-L2028)). Through `ClientSession.ListTools`, the original bytes are therefore not preserved: key order changes and numbers become `float64`. This matters for byte-level schema hashing (drift pinning). A canonical-JSON hash is not affected.
- **Lower level.** `Transport.Connect` returns a `Connection` with `Read`/`Write` of `jsonrpc.Message` ([mcp/transport.go#L73-L85](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/transport.go#L73-L85)). The `jsonrpc` package is public "for users implementing their own transports" (README). Both `Server` and `Client` take `AddSendingMiddleware` and `AddReceivingMiddleware`, typed `Middleware func(MethodHandler) MethodHandler` ([mcp/shared.go#L112-L127](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/shared.go#L112-L127), [mcp/server.go#L2095-L2113](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/server.go#L2095-L2113)).

### Sessions

- `getServer` runs for each new session, so the Gateway can return a separate `*Server` with its own tool set for each user or session ([mcp/streamable.go#L283-L288](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/streamable.go#L283-L288)). The docs show building a server per request with a shared `SchemaCache` ([docs/server.md](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/docs/server.md)).
- In `Stateless` mode there is no `Mcp-Session-Id`, server-to-client requests are refused, and GET/DELETE return 405. This "aligns with the sessionless direction of the MCP spec; see SEP-2567" ([mcp/streamable.go#L148-L163](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/streamable.go#L148-L163)).
- Other session options: `SessionTimeout` for idle sessions, `EventStore` with `MemoryEventStore` for resumption ([mcp/event.go#L189-L300](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/mcp/event.go#L189-L300)), and `ServerOptions.GetSessionID`.

### Stability

- The written policy is semver, and a breaking change means a `/v2` import path. It covers `mcp`, `jsonrpc`, `auth`, `auth/extauth` and `oauthex`. Dropping a spec revision counts as breaking. Deprecated APIs keep working until the next major version ([CONTRIBUTING.md, "Versioning"](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/CONTRIBUTING.md#versioning)).
- Known v1 warts are listed for v2 in [docs/rough_edges.md](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/docs/rough_edges.md). One example: servers advertise `logging` by default.
- The ROADMAP lists Tier 1 SDK status (SEP-1730) as completed and Tasks (SEP-1686) as experimental ([ROADMAP.md](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/ROADMAP.md)).
- Minimum Go version: 1.25.0. Dependencies include `google/jsonschema-go`, `golang-jwt/jwt/v5` and `golang.org/x/oauth2` ([go.mod](https://github.com/modelcontextprotocol/go-sdk/blob/v1.9.0/go.mod)).

### Maintenance

Release dates, from the module proxy: v1.0.0 2025-09-30, v1.1.0 2025-10-29, v1.2.0 2025-12-19, v1.3.0 2026-01-25, v1.4.0 2026-02-27, v1.5.0 2026-03-31, v1.6.0 2026-04-30, v1.7.0 2026-07-27, v1.8.0 2026-09-04, v1.9.0 2026-11-17. `main` had a commit on 2026-12-01 (pseudo-version `v1.9.1-0.20261201105409-723d70e80d81`). The repo is under the `modelcontextprotocol` GitHub org.

## mcp-go: `mark3labs/mcp-go`

### Spec versions

- The code defines `2026-07-28` (latest), `2025-11-25` (the "latest legacy" version, the last with `initialize`), `2025-06-18`, `2025-03-26` and `2024-11-05` ([mcp/version.go#L8-L53](https://github.com/mark3labs/mcp-go/blob/v1.7.0/mcp/version.go#L8-L53)).
- The README still says it "implements … 2025-11-25, with backward compatibility for 2025-06-18, 2025-03-26, and 2024-11-05" ([README.md#L211](https://github.com/mark3labs/mcp-go/blob/v1.7.0/README.md#L211)), which disagrees with the code.
- The v1.0.0 release notes list "support the 2026-07-28 specification" (PR #951) ([release v1.0.0](https://github.com/mark3labs/mcp-go/releases/tag/v1.0.0)).
- The docs page [protocol-2026-07-28.mdx](https://github.com/mark3labs/mcp-go/blob/v1.7.0/www/docs/pages/protocol-2026-07-28.mdx) says one endpoint serves both eras, choosing per request. In the new era, sessions, `Mcp-Session-Id` and `Last-Event-ID` resumption are removed. Change notifications move from the standalone GET stream to `subscriptions/listen`. `ping`, `logging/setLevel` and `resources/(un)subscribe` are removed. Deployments that need per-session tools "can advertise only the revisions that provide it" with `WithStreamableHTTPProtocolVersions(mcp.LegacyProtocolVersions()...)`.

### Transports

- **Server:** `NewStreamableHTTPServer` ([server/streamable_http.go#L397](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/streamable_http.go#L397)), `NewSSEServer` ([server/sse.go#L454](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/sse.go#L454)), `NewStdioServer` ([server/stdio.go#L448](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/stdio.go#L448)). The package also has CORS and localhost-protection helpers (`http_cors.go`, `http_localhost.go`).
- **Client:** `NewStdioMCPClient` / `transport.NewStdio`, `NewStreamableHttpClient`, `NewSSEMCPClient`, `NewInProcessClient`, and OAuth variants for Streamable HTTP and SSE ([client/](https://github.com/mark3labs/mcp-go/tree/v1.7.0/client), [client/transport/](https://github.com/mark3labs/mcp-go/tree/v1.7.0/client/transport)). As with the official SDK, there is no automatic Streamable-to-SSE fallback.

### `tools/list_changed`

- `WithToolCapabilities(listChanged bool)` turns it on ([server/server.go#L648](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/server.go#L648)). `AddTool`, `AddTools`, `SetTools` and `DeleteTools` change the global set ([server/server.go#L1074-L1259](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/server.go#L1074-L1259)).
- Per-session `AddSessionTools` sends `notifications/tools/list_changed` to that session only, and only if the session is initialized and `listChanged` is on ([server/session.go#L499-L575](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/session.go#L499-L575)).
- The client registers notification callbacks with `Client.OnNotification` ([client/client.go#L233](https://github.com/mark3labs/mcp-go/blob/v1.7.0/client/client.go#L233)).

### Proxying and raw JSON

- **Schema out to Clients.** `Tool.RawInputSchema` and `RawOutputSchema` (`json.RawMessage`) are written verbatim as `inputSchema`/`outputSchema`. Setting both the raw and structured forms is an error ([mcp/tools.go#L797-L862](https://github.com/mark3labs/mcp-go/blob/v1.7.0/mcp/tools.go#L797-L862)).
- **Schema in from Upstreams.** Schemas are decoded into `ToolArgumentsSchema`, which has structured `type`, `properties`, `required`, `additionalProperties` and `$defs`. Other top-level keywords go into `AdditionalFields` as `json.Number`, and `PropertyOrder` keeps the top-level property order ([mcp/tools.go#L892-L913](https://github.com/mark3labs/mcp-go/blob/v1.7.0/mcp/tools.go#L892-L913)). The schema survives as data but is not byte-identical.
- **Arguments.** `CallToolParams.UnmarshalJSON` "preserves the original arguments JSON" ([mcp/tools.go#L136](https://github.com/mark3labs/mcp-go/blob/v1.7.0/mcp/tools.go#L136)).
- **Raw JSON-RPC.** The client transport `Interface.SendRequest` returns a `JSONRPCResponse` with `Result json.RawMessage`, and `Client.GetTransport()` exposes it ([client/transport/interface.go#L17-L72](https://github.com/mark3labs/mcp-go/blob/v1.7.0/client/transport/interface.go#L17-L72), [client/client.go#L1052](https://github.com/mark3labs/mcp-go/blob/v1.7.0/client/client.go#L1052)). An Upstream's raw `tools/list` bytes can therefore be read for hashing.
- **Interception.** `WithToolHandlerMiddleware`, `WithHooks`, and `WithToolFilter` ([server/server.go#L419-L606](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/server.go#L419-L606)). The tool filter applies to both `tools/list` and `tools/call` "as an access control boundary rather than just a visibility hint".

### Sessions

- `WithStateLess`, `WithSessionIdManager` and `WithSessionIdManagerResolver` (a pluggable session-ID store), and `WithHTTPContextFunc` to carry request data into the context ([server/streamable_http.go#L49-L208](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/streamable_http.go#L49-L208), [#L2437-L2441](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/streamable_http.go#L2437-L2441)).
- Per-session tools come through the `SessionWithTools` interface ([server/session.go#L35](https://github.com/mark3labs/mcp-go/blob/v1.7.0/server/session.go#L35)). Under 2026-07-28 these require pinning to legacy versions (see Spec versions above).
- `server/event_store.go` and `streamable_http_resume.go` provide resumption.

### Stability

- The module went from v0.43.0 (2025-11-02) to v1.0.0 on 2026-09-02, still at the import path `github.com/mark3labs/mcp-go` with no `/vN` suffix.
- No written compatibility or deprecation policy was found in [CONTRIBUTING.md](https://github.com/mark3labs/mcp-go/blob/v1.7.0/CONTRIBUTING.md), the README or the v1.0.0 release notes. The v1.0.0 notes do not label any change as breaking, but one entry moves the httptest helpers to `server/servertest` (PR #966).
- Minimum Go version: 1.25.5 ([go.mod](https://github.com/mark3labs/mcp-go/blob/v1.7.0/go.mod)).

### Maintenance

Release dates: v1.0.0 2026-09-02, v1.1.0 2026-09-15, v1.2.0 2026-10-08, v1.3.0 2026-10-14, v1.4.0 2026-10-22, v1.5.0 2026-10-30, v1.6.0 2026-11-18, v1.7.0 2026-11-27. `main` had a commit on 2026-12-01 (pseudo-version `v1.7.1-0.20261201141402-a462f35b6442`). The repo is under the `mark3labs` org.

## Smaller SDKs

- **ThinkInAIXYZ/go-mcp v0.2.30** (2026-11-15). It supports spec `2025-03-26` and `2024-11-05` only ([protocol/types.go#L3-L7](https://github.com/ThinkInAIXYZ/go-mcp/blob/v0.2.30/protocol/types.go#L3-L7)). It has client and server transports for stdio, SSE and Streamable HTTP, and a `notifications/tools/list_changed` constant ([transport/](https://github.com/ThinkInAIXYZ/go-mcp/tree/v0.2.30/transport)). It is still pre-1.0 and two spec revisions behind.
- **metoro-io/mcp-golang v0.16.1** (2026-02-25). The last commit on `main` was 2025-09-02. It speaks `2024-11-05` only ([server.go#L609](https://github.com/metoro-io/mcp-golang/blob/v0.16.1/server.go#L609)). Its transports are a server-only stdio and SSE, plus a "stateless HTTP" transport that is not Streamable HTTP, with a matching HTTP client ([transport/](https://github.com/metoro-io/mcp-golang/tree/v0.16.1/transport)). The server can send `notifications/tools/list_changed` ([server.go#L216](https://github.com/metoro-io/mcp-golang/blob/v0.16.1/server.go#L216)). It has no Streamable HTTP and no legacy-SSE client.

## Points that bear on the Gateway

These are facts to weigh in the decision ticket, not a recommendation.

- **Both leading SDKs cover all the transports the Gateway needs.** Each has a Streamable HTTP server, and stdio, Streamable HTTP and legacy SSE clients.
- **Spec 2026-07-28 removes protocol sessions, according to both SDKs' docs.** Per-session tool lists and the standalone GET notification stream belong to the older revisions. A per-user tool list needs either a per-request server (official SDK) or pinning to legacy versions (mcp-go). Otherwise the user must come from request auth on every call.
- **Byte-exact schema passthrough from Upstream to Client.** Outbound to Clients, both SDKs accept raw schema JSON. Inbound from Upstreams, both decode it by default. mcp-go makes the raw result bytes easy to reach through its transport interface. The official SDK needs its `Connection` / `jsonrpc` level for that.
- **Official SDK `AddTool` panics** on a missing or non-object input schema. Upstream schemas would need checking first.
- **Licences.** mcp-go is MIT. The official SDK is mid-move from MIT to Apache-2.0, with mixed licensing until that finishes.
