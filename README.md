# finjobsearch

Search published job listings in Finland, browse filter facets, and estimate Finnish net salary. finjobsearch is a local forwarding client for the hosted MCP service at www.jobcrawls.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_jobs`** — Searches active job listings on JobCrawls, an aggregator of jobs in Finland.
- **`list_job_filters`** — Returns the facet attributes jobs can be filtered by (for example field, location, job type, seniority level, skills and languages), with the values currently present in active listings and how many listings have each value.
- **`get_job_details`** — Returns the complete details of one JobCrawls listing by its id (the `id` field of a search_jobs result): full description, requirements, responsibilities, benefits, salary, company, location, application deadline and a direct link to the posting. Required: `jobId`.
- **`calculate_net_salary_finland`** — Gross-to-net salary calculator for Finland, from the JobCrawls tax iceberg calculator.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/finjobsearch mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "finjobsearch": {
      "command": "npx",
      "args": ["-y", "@reneturcios/finjobsearch", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/finjobsearch
docker run --rm ghcr.io/cloudcorprecords/finjobsearch search_jobs '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
finjobsearch search_jobs '{}'
finjobsearch list_job_filters '{}'
finjobsearch --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.jobcrawls.com/api/connector`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so finjobsearch sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `finjobsearch error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 4 tools.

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
