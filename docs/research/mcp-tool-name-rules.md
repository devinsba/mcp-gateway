# MCP tool-name rules and namespacing guidance

Research for [issue #19](https://github.com/devinsba/mcp-gateway/issues/19). Feeds the later decision on the gateway's Prefixed tool name format (Upstream name + separator + tool name). Facts only; no decision is made here.

Sources were read on 2026-12-02. The MCP spec was read from `modelcontextprotocol/modelcontextprotocol` at commit `d1671b88867e0a533e684deadcda3d3db8a41bfa` (main, 2026-12-01). VS Code source was read from `microsoft/vscode` `main` on the same day.

## Summary

| Source | Allowed characters | Length | Strength |
|---|---|---|---|
| MCP spec 2025-11-25, 2026-07-28 (latest), draft | `A-Z a-z 0-9 _ - .` | 1–128 | SHOULD (not MUST) |
| SEP-986 document text (Final) | `A-Z a-z 0-9 _ - . /` | 1–64 | SHOULD; superseded by the spec text above |
| Claude Messages API, custom tool `name` | `^[a-zA-Z0-9_-]{1,128}$` | 1–128 | Enforced (400) |
| OpenAI function `name` | `a-z A-Z 0-9 _ -` | max 64 | Enforced by API |
| Claude Code (exposed name `mcp__<server>__<tool>`) | inherits Claude API | full name ≤ 128, else tool dropped | Enforced client-side since v2.1.292 |
| VS Code (exposed name `mcp_<server>_<tool>`) | `[a-z0-9_-]` (others → `_`) | full id truncated to 64; prefix ≤ 18 | Enforced client-side, silent truncation |
| Cursor | not documented | server + tool ≤ 60 (forum staff reply only) | Unverified |
| Claude Desktop | not documented | not documented | Unverified |

Key gaps a gateway name can fall into:

- The spec permits `.`, but the Claude API and the OpenAI API both reject `.` in tool names. VS Code rewrites `.` to `_`.
- The spec permits 128 characters. OpenAI caps at 64, VS Code truncates to 64, Cursor reportedly caps server + tool at 60. Claude (API and Claude Code) allows 128.
- Clients add their own prefix on top of whatever name the gateway exposes, and that prefix counts toward their limit.

## 1. MCP specification

### Tool name format (normative text)

The `Tool Names` section of [server/tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) in the latest spec version (`2026-07-28`, marked "latest" in `docs/docs.json`; `LATEST_PROTOCOL_VERSION = "2026-07-28"` in `schema/2026-07-28/schema.ts`) says, verbatim:

> - Tool names **SHOULD** be between 1 and 128 characters in length (inclusive).
> - Tool names **SHOULD** be considered case-sensitive.
> - The following **SHOULD** be the only allowed characters: uppercase and lowercase ASCII letters (A-Z, a-z), digits (0-9), underscore (\_), hyphen (-), and dot (.)
> - Tool names **SHOULD NOT** contain spaces, commas, or other special characters.
> - Tool names **SHOULD** be unique within a server.
> - Example valid tool names: `getUser`, `DATA_EXPORT_v2`, `admin.tools.list`

Source: `docs/specification/2026-07-28/server/tools.mdx` lines 314–325. The same text appears in `2025-11-25` (lines 217–228) and `draft`. The `2025-06-18` version has no tool-name rules.

Every rule is SHOULD. Nothing in the spec makes a non-conforming name a protocol error. The schema types `name` as a plain `string` (`BaseMetadata.name`, `schema/2026-07-28/schema.ts`).

The rules were introduced in 2025-11-25: the [2025-11-25 changelog](https://modelcontextprotocol.io/specification/2025-11-25/changelog) item 4 reads "Provide guidance on tool names ([SEP-986](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/1603))".

### SEP-986 vs. the spec text

[SEP-986 "Specify Format for Tool Names"](https://modelcontextprotocol.io/community/seps/986-specify-format-for-tool-names) (`seps/986-specify-format-for-tool-names.md`, Status: Final) still says 1–64 characters and allows forward slash (`/`), with the example `user-profile/update`. The normative spec text that shipped says 1–128 and drops `/`. The spec page is what implementations follow; the SEP document was not updated to match. No other SEP in `seps/` changes tool-name format.

### Namespacing and collisions across servers

New in `2026-07-28` (also in `draft`), directly after the rules above (`tools.mdx` lines 327–337), verbatim:

> Tool name uniqueness is scoped to a single server. Clients or proxies that aggregate tools from multiple servers **MAY** encounter naming collisions (for example, two servers each exposing a `search` tool) and **SHOULD** implement a disambiguation strategy such as prefixing tool names with a server identifier.
>
> The server `name` (from `serverInfo`) is not guaranteed to be unique across servers and **SHOULD NOT** be relied upon for disambiguation.

The spec prescribes no separator, prefix format or length budget for prefixed names. A prefixed name the gateway exposes is itself an MCP tool name, so the tool-name SHOULDs above apply to it.

### Related: `Mcp-Name` header (Streamable HTTP, 2026-07-28)

The Streamable HTTP transport now requires an `Mcp-Name` header carrying `params.name` on `tools/call` ([basic/transports/streamable-http](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http), lines 289–297). Because tool names are only SHOULD-constrained, a name outside the header-safe set is sent as `Mcp-Name: =?base64?{value}?=`, and servers and intermediaries "**MUST** decode an encoded `Mcp-Name` ... value before comparing it to the corresponding request body value" (lines 494–514). Names within the spec's character set are plain header-safe ASCII.

## 2. LLM API limits

### Claude Messages API

Custom tool `name`: "Must match the regex `^[a-zA-Z0-9_-]{1,128}$`" ([Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)). The [Messages API reference](https://platform.claude.com/docs/en/api/messages) gives `minLength: 1, maxLength: 128, pattern: ^[a-zA-Z0-9_-]{1,128}$`. No dot.

### OpenAI

`ChatCompletionFunctions.name` and `FunctionObject.name`: "Must be a-z, A-Z, 0-9, or contain underscores and dashes, with a maximum length of 64." Source: [openai/openai-openapi `openapi.yaml`](https://github.com/openai/openai-openapi/blob/manual_spec/openapi.yaml) (`manual_spec` branch). platform.openai.com was not reachable from this session. No dot.

This 64-character API limit is the origin of the commonly cited "64-char limit". It is not the Claude API limit, which is 128.

## 3. Clients

### Claude Code

- Exposed name is `mcp__<server>__<tool>`; permission rules use `mcp__<server>__*` and `mcp__<server>__<tool>` ([permissions](https://code.claude.com/docs/en/permissions)).
- Plugin-bundled servers: `mcp__plugin_<plugin-name>_<server-name>__<tool-name>`, "where any character outside `A-Z`, `a-z`, `0-9`, `_`, and `-` is replaced with `_`" ([MCP docs, Plugin MCP tool names](https://code.claude.com/docs/en/mcp)).
- Length: "Claude Code leaves an MCP tool out of the tools it sends to Claude when its full name is over 128 characters. The Claude API rejects a request that includes such a tool, so leaving the tool out keeps the server's other tools working." ([MCP docs, Tools with names longer than 128 characters](https://code.claude.com/docs/en/mcp#tools-with-names-longer-than-128-characters)). The debug log says `Tool "mcp__<server>__<tool>" is not sent to Claude: its name has <N> characters and the API accepts at most 128`. "Before v2.1.292, Claude Code sent the tool anyway, and the API rejected every request that included it" ([errors](https://code.claude.com/docs/en/errors#mcp-tool-name-over-128-characters)).
- So through Claude Code the gateway's tool name budget is 128 − `len("mcp__") − len(<client-side server key>) − len("__")`. The server key is whatever the user names the gateway in their MCP config.
- Not found in the docs: how Claude Code handles a `.` (or other character) inside the tool segment for a non-plugin server. The documented sanitisation covers plugin names and server names only.

Note: older third-party reports (e.g. a [Drupal MCP issue](https://git.drupalcode.org/project/mcp/-/work_items/3528937)) describe a 64-character Claude Code limit. The current first-party docs say 128.

### VS Code (GitHub Copilot Chat)

From `src/vs/workbench/contrib/mcp/common/mcpTypes.ts` and `mcpServer.ts` on [microsoft/vscode main](https://github.com/microsoft/vscode/blob/main/src/vs/workbench/contrib/mcp/common/mcpServer.ts):

- `McpToolName { Prefix = 'mcp_', MaxPrefixLen = 18, MaxLength = 64 }`.
- Prefix: `McpPrefixGenerator.take()` lowercases the server's announced `serverInfo.title`/`name` (or the `mcp.json` key), replaces runs of `[^a-z0-9_.-]` with `_`, and trims it so `mcp_` + name + optional numeric collision suffix + `_` fits in 18 characters. Servers with the same name get suffixes `2`, `3`, … (VS Code issue #299749).
- Tool name: names matching `/[^a-z0-9_-]/gi` log a warning ("Tools names may only contain [a-z0-9_-]") and have those characters replaced with `_`.
- Final id: `(prefix + tool.name).replaceAll('.', '_').slice(0, 64)`, a silent truncation to 64 characters. Two long names that share their first 64 characters would collide after truncation; no collision handling for that case was found in this code.
- Net budget for the gateway's tool name in VS Code: 64 − prefix length (prefix up to 18), so at least 46 characters before truncation.

VS Code docs (code.visualstudio.com) were not reachable from this session; the above is from source only.

### Cursor

Cursor is closed source and cursor.com / forum.cursor.com were not reachable from this session. Web search summaries of Cursor forum threads ([Google GWS CLI tool names too long?](https://forum.cursor.com/t/google-gws-cli-tool-names-too-long/153918), [PostHog MCP Tool Names Too Long](https://forum.cursor.com/t/posthog-mcp-tool-names-too-long/155408)) report a Cursor staff reply that the combined server name + tool name may not exceed 60 characters, and that this is a Cursor limit, not an MCP one. No official Cursor documentation of the rule was found. Treat as unverified; what happens to an over-limit tool (dropped, truncated, warned) was not confirmed.

### Claude Desktop

No public documentation or source for Claude Desktop's MCP tool naming or limits was found. It calls the Claude API, so the API's `^[a-zA-Z0-9_-]{1,128}$` applies to whatever name it sends, but its prefix scheme and its handling of over-limit or invalid names are unverified.

## 4. Implications to carry into the decision (facts, not a choice)

- The only characters accepted by every surface checked are `A-Z a-z 0-9 _ -`. `.` is spec-legal but rejected by the Claude and OpenAI APIs and rewritten by VS Code. `/` is not in the shipped spec.
- The tightest documented limits on the full name the model sees are 60 (Cursor, server + tool, unverified) and 64 (VS Code, OpenAI). Each client adds its own prefix to the name the gateway exposes.
- The spec says aggregators SHOULD disambiguate, suggests a server-identifier prefix, and says not to rely on `serverInfo.name` for it. It sets no separator or format.

## Not verified / follow-ups

- Claude Desktop naming and limits (no public source).
- Cursor limit and behaviour (forum only; host unreachable).
- Claude Code handling of `.` in the tool segment for non-plugin servers.
- Why SEP-986's document text (64, `/`) differs from the shipped spec text (128, no `/`). The PR discussion ([#1603](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/1603)) was not read.
