# @pipeworx/fema-nri

FEMA National Risk Index for every US county and census tract: composite natural-hazard risk score and rating, expected annual loss, social vulnerability, community resilience and per-hazard scores, with the NRI release version cited.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 5749+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `nri_county(county_fips | county + state)` — one county's composite score and rating, expected annual loss in dollars, social vulnerability, community resilience, and a score, rating and loss for each of 18 hazards (hurricane, riverine and coastal flooding, tornado, wildfire, earthquake, heat wave, hail, drought and others), riskiest first.
- `nri_tracts(county_fips | tract_fips, limit, offset)` — census-tract level. A county FIPS lists that county's riskiest tracts with paging; an 11-digit tract FIPS returns one tract.

Every answer carries `nri_version` (for example "December 2025").

## Auth

Keyless.

## Data sources

- FEMA, National Risk Index (county and census-tract releases). Public; each call is a live request.

Notes for the next person:

- Cache: gateway `cacheTtl` is 86400 s. FEMA publishes a new NRI release about once a year (the answer cites it in `nri_version`), so a day-old answer is never stale in a way a caller could notice.
- Scores are national percentiles from 0 to 100. Dollar figures are separate fields.
- A hazard that does not apply to a place has a null score and the rating "Not Applicable". That is not zero risk, and the tool says so.
- Higher social vulnerability means more vulnerable; higher community resilience means more resilient.
- Where a county name matches more than one county, the answer lists the candidates and asks for the FIPS code.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "fema-nri": {
      "url": "https://gateway.pipeworx.io/fema-nri/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/fema-nri/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/fema-nri/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/fema-nri/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 5749+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/nri_county \
  -H 'Content-Type: application/json' \
  -d '{"county_fips":"48201"}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/nri_county`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-fema-nri` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/fema-nri/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "fema-nri": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-fema-nri"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Fema Nri data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
