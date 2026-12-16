# Protocol and tool reference

## Transport

Send JSON-RPC 2.0 requests as `Content-Type: application/json`, accepting `application/json, text/event-stream`. The anonymous endpoints use stateless POST requests and return JSON. GET and DELETE return HTTP 405. No session identifier is needed.

The adapter supports protocol versions `2025-03-26`, `2025-06-18`, `2025-11-25` and `2026-07-28`. The first three use `initialize`; notifications `notifications/initialized` and `notifications/cancelled` return HTTP 202. `ping`, `tools/list` and `tools/call` are supported.

For `2026-07-28`, use `server/discover` rather than `initialize`. The request metadata must contain `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities`; mirror the protocol in `MCP-Protocol-Version` and method in `Mcp-Method`. Tool calls also require `Mcp-Name` matching the tool name. Use `tools/list` for the live tool schemas; the source snapshot in this repository predates discovery.

Browser requests carrying an Origin header must use the endpoint origin or `https://thelistaccess.nl`. This is not a browser CORS proxy. Request bodies are limited to 16 KiB; JSON-RPC batches and unknown methods or arguments are rejected. Responses use `Cache-Control: no-store` and `X-Robots-Tag: noindex`.

## Refresh an existing connection

Call `tools/list` on the existing server and replace locally cached tool definitions. Check that the response contains `search_events`, `discover` and `related_events`. Add the two new tools to a fixed allowlist if you use one. Keep the existing URL, server identity and authentication. See the [client-specific refresh steps](../README.md#existing-partners-refresh-your-tools).

```json
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
```

This request uses the legacy protocol flow described above. For `2026-07-28`, include the required metadata and headers. No tool-list cursor is supported. Do not confuse `server/discover`, which negotiates the protocol, with the `discover` tool, which finds entities in the calendar.

## search_events

All arguments are optional. All supplied filters are combined. Dates use Europe/Amsterdam and include overnight events overlapping the selected days.

| Argument | Type | Meaning |
| --- | --- | --- |
| `q` | string, at most 150 characters | Event, artist or organizer text; all terms must match. |
| `city` | string, at most 100 characters | City name, such as Amsterdam or Utrecht; omit for all cities. |
| `genre` | string, at most 100 characters | Music genre, such as House or Techno; uses published genre labels and calendar aliases. |
| `venue` | string, at most 100 characters | Venue name; combine with city for similarly named venues. |
| `from` | YYYY-MM-DD string | Inclusive start date. |
| `to` | YYYY-MM-DD string | Inclusive end date; must not precede `from`. |
| `guestlist` | boolean | Public route only: true selects listed guestlist actions; admission remains unconfirmed. False does not exclude guestlists. |
| `page` | integer, 1–99999 | Result page, default 1. Use the returned `nextPage` with unchanged filters and limit. Out-of-range pages return an error. |
| `limit` | integer, 1–20 | Maximum events per page, default 10. |

`tools/list` is the machine-readable schema authority. The editorial route has the same arguments except `guestlist`, which is rejected even when false.

### search_events results

Successful tool calls return matching JSON in a text content block and `structuredContent`, with `isError: false`. Results include `total`, `page`, `limit`, `pages`, `hasMore`, `nextPage`, `filters`, `events`, `notice` and `documentation`. The editorial route also identifies `selection: editorial-v1`.

Public event results include canonical event links and available provenance/review fields. The editorial route uses an allowlist of factual fields and a compact `sourceReview` summary. Counts and pagination reflect its restricted selection.

Invalid tool arguments return `isError: true` without a fabricated empty result set. Transport, protocol and unknown-tool errors use JSON-RPC errors. Temporary backend errors disclose no internal storage details.


## discover

Find entities with matching upcoming events. All filters are combined. `type` defaults to `artist`; choose `artist`, `venue`, `city`, `genre`, `theme` or `organizer`.

| Argument | Meaning |
| --- | --- |
| `q` | Entity names and confirmed aliases; at most 150 characters. |
| `eventQuery` | Terms that must match event information; at most 150 characters. |
| `city`, `genre`, `venue` | Restrict matching events by city, music or venue. |
| `artist`, `organizer`, `theme` | Require an artist, organizer or published theme ID. Use theme IDs returned by discovery. |
| `from`, `to` | Inclusive YYYY-MM-DD dates in Europe/Amsterdam. Explicit ranges include overnight overlap. |
| `filter` | `alles`, `vandaag`, `morgen` or `weekend`. Tomorrow selects events starting tomorrow. |
| `genreScope` | Default `event`: the event's music. `artist` uses confirmed artist-profile genres and is valid only with `type: artist`. |
| `scope` | Local public agenda URL, at most 2400 characters. Its collection filters are preserved. External and private URLs are rejected. |
| `page`, `limit` | Page 1–99999; limit 1–20. Defaults: page 1, limit 10. Follow `nextPage` with unchanged filters. |

Event music does not establish an artist's musical style. Unknown artist genres stay unknown.

Parameters for `tools/call`:

```json
{"name":"discover","arguments":{"type":"artist","city":"Utrecht","genre":"House","from":"2027-02-01","to":"2027-02-28","limit":3}}
```

Results include `type`, `filters`, `total`, `page`, `limit`, `pages`, `hasMore`, `nextPage`, `items` and `notice`. Each item has an identity, name, canonical URL, contextual URL, matching-event count, reasons and event examples. Examples retain `sourceReviewPending`. The editorial response omits item aliases and artist-profile genres, and adds `selection: editorial-v1`.

## related_events

Supply the `slug` from an earlier event-search result. The reference must exist in the chosen public or editorial selection. Results contain alternatives and their factual match reasons: shared artists, music, organizer or venue, with a city/period fallback when no stronger match is available.

Optional filters are `q`, `eventQuery`, `city`, `genre`, `venue`, `organizer`, `from`, `to`, `filter`, `artist`, `theme` and `scope`. Here `q` matches event text. `limit` defaults to 3 and accepts 1–20. This tool does not accept `type`, `genreScope` or `page`.

Without a supplied selection, matches stay in the reference city and within 45 days of the reference date. For a past reference, the date anchor is today. Supplied filters remain in force; the 45-day bound still applies. The reference itself, sold-out alternatives and alternatives with pending source review or unresolved source questions are excluded.

This example uses an existing event slug. For another event, replace it with the slug returned by `search_events`.

```json
{"name":"related_events","arguments":{"slug":"oud-nieuw-kantine-beton-t-utrecht-2026-12-31","limit":3}}
```

Results include `reference`, `filters`, `items` and `notice`; the editorial route adds `selection: editorial-v1`. Items contain `event` and `reasons`. Both endpoints use compact factual event fields with `sourceReview.pending` and `sourceReview.unresolvedCount`. There is no total, pagination, ticket-status field or live ticket-stock check.

## Confirm the refresh

Call each tool with a small limit. Check `isError`, the chosen city/dates, pagination for search and discovery, and the reasons returned by related events. Empty results are valid and do not prove an execution failure. Source warnings remain unresolved; none of these calls buys tickets or confirms admission.

The public HTTP discovery endpoint is [`/api/discovery`](https://thelistaccess.nl/api/discovery). It uses the public selection. Keep the restricted MCP endpoint for editorial queries.
