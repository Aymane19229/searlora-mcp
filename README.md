<p align="center">
  <img src="logo.png" alt="Searlora logo" width="96" height="96">
</p>

<h1 align="center">Searlora MCP server</h1>

<p align="center">
  Ask your AI assistant about the saved AI-answer evidence for your SEO clients: mentions, citations, actions and Search Console data.
</p>

<p align="center">
  <a href="https://searlora.com/integrations/mcp">Setup guide</a> ·
  <a href="https://searlora.com/developers/api">REST API</a> ·
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.searlora">Official MCP Registry</a> ·
  <a href="https://searlora.com">Website</a>
</p>

---

[Searlora](https://searlora.com) is an AI search visibility tool for independent SEO consultants and small agencies. Each week it asks ChatGPT, Gemini, Perplexity, Google AI Overviews and AI Mode the questions a client's buyers ask, keeps every answer with its engine, market and date, and records whether the client was named and whether its site was cited.

The MCP server lets a compatible assistant read that saved evidence. It does not run new checks: an assistant cannot start a paid check.

This repository documents the hosted server. There is nothing to install or run: your client connects to the URL below.

![Searlora project overview, filled with an invented example client](screenshot.png)

*The screenshot uses invented example data.*

## Server

| | |
|---|---|
| URL | `https://searlora.com/api/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth (dynamic client registration). No API key is pasted into the assistant. |
| Access | Read-only by default. A workspace owner or admin can allow edits to tracked questions or action statuses during consent. |
| Plans | Pro and Agency. The 14-day trial lets you set up a project but not connect an assistant. |
| Registry name | `com.searlora/searlora` |

A request without credentials gets a `401` whose `WWW-Authenticate` header points at `/.well-known/oauth-protected-resource/mcp`, so clients that support MCP authorization start the sign-in themselves. During sign-in you choose the workspace and the projects this connection may read.

## Connect

### Claude (web and desktop)

Open Connectors, add a custom connector, paste `https://searlora.com/api/mcp`, then start the sign-in. Choose the workspace and projects, and approve access.

### ChatGPT

Add a custom MCP app with the same URL and connect it. Complete the Searlora sign-in, select the projects to share, then enable the Searlora app in a new chat.

### Claude Code

```bash
claude mcp add --transport http searlora https://searlora.com/api/mcp
# then open /mcp in Claude Code to sign in
```

### Codex CLI

```bash
codex mcp add searlora --url https://searlora.com/api/mcp
codex mcp login searlora
```

### Cursor, VS Code and other clients

Add a remote Streamable HTTP server with OAuth:

```json
{
  "mcpServers": {
    "searlora": {
      "url": "https://searlora.com/api/mcp"
    }
  }
}
```

The same file is in [`examples/mcp.json`](examples/mcp.json). Menu names vary between clients and versions.

## Tools

Reading tools are available on every connection. The three write tools appear only when `actions:write` or `prompts:write` was granted during consent.

| Tool | Returns |
|---|---|
| `get_account_info` | Plan, access and API/MCP usage |
| `get_metric_definitions` | Meaning and limits of mentions, citations, clicks and samples |
| `list_projects` | Projects visible to this connection |
| `get_project` | One project's setup, competitors and latest check |
| `get_client_brief` | Latest saved counts, change signal, cited pages and current actions |
| `get_client_evidence_packet` | Brief, period summary and citations for a date range in one export |
| `get_ai_traffic_snapshot` | Captured GA4 traffic or the last saved report section |
| `list_reports` / `get_report` | Frozen client report snapshots |
| `get_project_summary` | Saved answer rates and daily trend over up to 31 UTC days |
| `get_project_changes` | Gained and lost mentions and citations between the latest two comparable checks |
| `list_question_stats` | Measured results per tracked question |
| `list_checks` / `get_check` | Saved checks and their individual answer samples |
| `list_prompt_responses` | Saved answers for one tracked question across checks |
| `list_sources` | Pages cited in one check |
| `list_citation_history` | Citation snapshots across finished checks |
| `get_citation_insights` | Top cited pages, competitor gaps and answers citing an exact URL |
| `list_actions` | Evidence-backed actions and their statuses |
| `get_search_console` | Latest completed Search Console sync for the project |
| `set_action_status` | Change an action's status (needs `actions:write`) |
| `create_tracked_question` / `update_tracked_question` | Add, edit or pause a tracked question (needs `prompts:write`) |

## Questions to try

- "List my projects and show the latest saved check for one client, with the engine, market and date."
- "Which tracked questions named this client in the last completed check? Show the answer and citations."
- "For the last 30 days, which pages were cited where a competitor appeared but the client did not?"

## Limits

- Answers are samples. AI engines answer differently from one run to the next, so Searlora reports counts over a set of questions, not a ranking.
- A mention in an AI answer, a cited page and a Google Search Console click are separate findings.
- A failed or pending check is not evidence that a brand was absent.
- REST requests and MCP tool calls share a monthly allowance: 20,000 calls on Pro, 50,000 on Agency.

## Support

support@searlora.com · [searlora.com/integrations/mcp](https://searlora.com/integrations/mcp)
