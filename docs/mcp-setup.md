# RepoMori MCP Setup

RepoMori includes a dependency-free MCP stdio bridge. It exposes local repository memory tools without calling an AI model, network service, or provider API.

## Recommended Agent Startup Path

Use this sequence when connecting a new MCP-capable agent to a RepoMori-backed
repository:

1. Prepare local state with `init` and `memory`.
2. Start the MCP server from the configured checkout.
3. Call `repomori_schema_list` to confirm the bridge and schema catalog.
4. Call `repomori_compat_check` against the snapshot directory.
5. Call `repomori_brief_build` for the compact current-state summary.
6. Call `repomori_context_build` for the specific task question.
7. Call `repomori_file_get` only when exact source text is needed.

Keep packs, handoffs, logs, and generated reports on `D:\...` paths or hidden
`.repomori-*` directories. RepoMori's MCP bridge is local-only; the client may
be an AI application, but RepoMori itself does not call a model provider or
network service.

## OpenAI Prompt Caching Note

RepoMori does not call OpenAI APIs, but agents that use RepoMori output with
OpenAI models should keep the model-facing prompt layout cache-friendly:

- put stable system/developer instructions, tool definitions, schemas, and
  reusable RepoMori method guidance first;
- keep dynamic or volatile user questions, latest command output, fresh diffs,
  and exact source snippets near the end;
- avoid rewriting the early prefix between turns unless the agent really needs a
  new policy or tool set;
- prefer stable tool definitions plus per-turn tool selection over changing the
  whole tool list;
- monitor `usage.prompt_tokens_details.cached_tokens` in OpenAI responses when
  measuring cost and latency.

OpenAI prompt caching is automatic for eligible requests, but exact prefix
stability matters. Design prompts so the repeated prefix can reach at least
1024 tokens, and remember that cache hits are counted in 128-token increments.
Use `prompt_cache_key` consistently when a client sends many requests that share
the same long prefix.

## Start The Server

```powershell
python -m repomori mcp --config D:\Dev\RepoMori\repomori.toml
```

MCP clients usually start this command for you. A typical client config looks like:

```json
{
  "mcpServers": {
    "repomori": {
      "command": "python",
      "args": [
        "-m",
        "repomori",
        "mcp",
        "--config",
        "D:\\Dev\\RepoMori\\repomori.toml"
      ]
    }
  }
}
```

## Prepare A Repo Config

```powershell
python -m repomori init D:\Dev\RepoMori --out-dir D:\Dev\RepoMori\.repomori-packs --force
python -m repomori memory --config D:\Dev\RepoMori\repomori.toml --json
```

The MCP tools use the latest snapshot pack from the configured timeline when a tool call does not provide `pack`.
`repomori_memory_run` also reuses that latest pack as the incremental base for
the next snapshot unless the tool call sets `incremental` to `false`.
Set `diff_context` to `true` on `repomori_memory_run` to write changed-files
context artifacts beside the new snapshot reports.
`repomori_memory_run` also accepts:
`anchor_out` (export a timeline anchor), `anchor_verify` (validate it immediately),
and `allow_unverified_anchor` (continue with a warning instead of failing the call).
It can also accept `handoff_quality_profile` (`safe`, `ci`, or `strict`) to make
generated handoff quality visible as a memory run status.
Call `repomori_brief_build` when an agent needs one concise start point for the
latest timeline state.
Call `repomori_chain_verify` to check that the snapshot timeline hash chain has
not been edited, reordered, or corrupted.
Call `repomori_anchor_build` when you want a compact proof record for the
current chain head that can be copied outside the snapshot directory.
Call `repomori_anchor_verify` to check that exported proof later and compare it
with the configured current timeline.
Call `repomori_pack_inspect` when an agent needs pack storage, language,
vocabulary, source-manifest, or verification context before choosing what to
query or retrieve.
Call `repomori_pack_inspect_diff` when an agent needs structural movement
between two packs, including storage, language, vocabulary, and changed-file
manifests.
Call `repomori_timeline_search` to ask when a path, symbol, or concept appeared
across snapshot packs. Call the handoff score/triage/quality/improve/archive
tools when a receiving agent needs a stronger handoff package or a portable zip.
Use `repomori_handoff_health` when you want one operational report that combines
those handoff checks with optional local improvement and archive output.

## Tools

- `repomori_help`
- `repomori_memory_run`
- `repomori_brief_build`
- `repomori_chain_verify`
- `repomori_anchor_build`
- `repomori_anchor_verify`
- `repomori_timeline_read`
- `repomori_timeline_search`
- `repomori_stats_read`
- `repomori_doctor_run`
- `repomori_pack_inspect`
- `repomori_pack_inspect_diff`
- `repomori_query_run`
- `repomori_context_build`
- `repomori_diff_context_build`
- `repomori_handoff_build`
- `repomori_handoff_score`
- `repomori_handoff_triage`
- `repomori_handoff_quality`
- `repomori_handoff_improve`
- `repomori_handoff_archive`
- `repomori_handoff_health`
- `repomori_capsule_build`
- `repomori_file_get`
- `repomori_compat_check`
- `repomori_schema_list`

## Smoke Test By Hand

```powershell
$request = '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
$request | python -m repomori mcp --config D:\Dev\RepoMori\repomori.toml

$compat = '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"repomori_compat_check","arguments":{"snapshot_dir":"D:\\Dev\\RepoMori\\.repomori-packs","require_handoff":false}}}'
$compat | python -m repomori mcp --config D:\Dev\RepoMori\repomori.toml
```

The first command returns `repomori.mcp.tools.v1`; the compat call returns
`repomori.compat.v1` inside `structuredContent`.

## Minimal Tool Calls

Use these examples to check that an agent can consume the same local state a
human would inspect from the CLI:

```powershell
$schema = '{"jsonrpc":"2.0","id":"schema","method":"tools/call","params":{"name":"repomori_schema_list","arguments":{}}}'
$schema | python -m repomori mcp --config D:\Dev\RepoMori\repomori.toml

$brief = '{"jsonrpc":"2.0","id":"brief","method":"tools/call","params":{"name":"repomori_brief_build","arguments":{"timeline_limit":5}}}'
$brief | python -m repomori mcp --config D:\Dev\RepoMori\repomori.toml

$context = '{"jsonrpc":"2.0","id":"context","method":"tools/call","params":{"name":"repomori_context_build","arguments":{"question":"where is storage handled?","max_files":5,"snippet_lines":12}}}'
$context | python -m repomori mcp --config D:\Dev\RepoMori\repomori.toml

$file = '{"jsonrpc":"2.0","id":"file","method":"tools/call","params":{"name":"repomori_file_get","arguments":{"path":"repomori/codec.py"}}}'
$file | python -m repomori mcp --config D:\Dev\RepoMori\repomori.toml
```

Expected result shapes:

- `repomori_schema_list` returns `repomori.schema.catalog.v1`.
- `repomori_brief_build` returns a compact timeline brief.
- `repomori_context_build` returns `repomori.context.v1` with ranked sources,
  line-numbered snippets, and a source manifest.
- `repomori_file_get` returns exact file content when it can decode the file,
  plus base64 for byte-accurate recovery.

If a tool returns `isError: true`, treat it as an application-level RepoMori
failure such as a missing pack or unhealthy snapshot directory. JSON-RPC errors
are reserved for invalid MCP protocol requests or unknown tools.
