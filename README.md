# workfolio

A freelance developer's published site: about, services, portfolio cases, blog and search. workfolio is a local forwarding client for the hosted MCP service at ifreework.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`get_about`** — About page: who Andrey Zubar is, experience, stack and how he works.
- **`list_services`** — Services offered (AI agents and RAG, Telegram bots, CRM, Laravel backend, integrations, security, crypto).
- **`get_service`** — Full text of one service page as Markdown.
- **`list_portfolio`** — Completed portfolio projects with category, tags and summary; filter by category slug/title or tag; paginated.
- **`get_portfolio_item`** — Full case description of one project as Markdown.
- **`list_blog_posts`** — Blog articles, newest first; filter by category; paginated.
- **`get_blog_post`** — Full text of one blog article as Markdown.
- **`get_contact`** — Telegram and e-mail of the developer and how to send a message.
- **`search_content`** — Keyword search across About, Services, Portfolio and Blog; returns ranked pages with snippets and urls. Required: `query`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/workfolio mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "workfolio": {
      "command": "npx",
      "args": ["-y", "@reneturcios/workfolio", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/workfolio
docker run --rm ghcr.io/cloudcorprecords/workfolio get_about '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
workfolio get_about '{}'
workfolio list_services '{}'
workfolio --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://ifreework.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so workfolio sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `workfolio error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 9 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
