# The List Access MCP adapter

Read-only event search and discovery for the Dutch festival and club-night calendar at [The List Access](https://thelistaccess.nl). This repository contains partner documentation and a historical adapter source snapshot.

| Connection | URL |
| --- | --- |
| Public event calendar | `https://thelistaccess.nl/api/mcp` |
| Restricted editorial calendar | `https://thelistaccess.nl/api/mcp/claude` |
| User guide | https://thelistaccess.nl/events/data/mcp |
| Registry name | `nl.thelistaccess/events` |

## Connect

Add a remote MCP server in your client using the public endpoint above. The endpoint uses Streamable HTTP and requires no account or API key. It accepts JSON-RPC POST requests; opening it as a normal browser page returns HTTP 405. Read the user guide in a browser instead.

## Tools

| Tool | Purpose |
| --- | --- |
| `search_events` | Search events by text, city, genre, venue and dates. Existing arguments, responses and pagination remain unchanged. |
| `discover` | Find artists, venues, cities, genres, themes and organizers with matching upcoming events. |
| `related_events` | Find alternatives to an event, with factual match reasons and the supplied filters preserved. |

All three tools are available on both endpoints. The editorial endpoint applies its restricted selection before filtering, counts and related matches. Only public `search_events` accepts `guestlist`. See [arguments and result formats](docs/PROTOCOL.md).

## Existing partners: refresh your tools

Keep your existing connection, server URL, server name and authentication. Do not remove the connection or create a replacement.

1. Reload the tool list on the same connection. For a custom client, call `tools/list` again and replace cached tool definitions; reinitialize the MCP session if needed.
2. Check for `search_events`, `discover` and `related_events`. Add the two new names to any fixed tool allowlist alongside `search_events`.
3. Start a new conversation if the current one still uses the old definitions. Automatic refresh depends on the client.

In **Claude**, open the existing connector under Plugins or Connectors, use the three-dot menu and select **Refresh tools list**. Check Permissions without changing existing permissions. Refresh public and editorial connections separately if you use both.

If you manage a **ChatGPT app**, open its existing registration, choose **MCP → Rescan**, and check that all three tools are **Published**. Users can then open a new conversation with the existing app. This hosted server-tool update does not require a new app package.

A pre-existing Sites connection may use OAuth on its own hosting URL. Keep that URL and sign-in route. The anonymous endpoints above are not replacements for it.

If refresh fails, keep the working connection and [report the error](https://thelistaccess.nl/contact). Existing `search_events` requests remain supported.

```sh
curl --fail-with-body https://thelistaccess.nl/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"example-client","version":"1.0"}}}'

curl --fail-with-body https://thelistaccess.nl/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_events","arguments":{"city":"Amsterdam","genre":"Techno","limit":5}}}'
```

## Source scope

[`src/event-mcp.ts`](src/event-mcp.ts) is a source snapshot from 12 November 2026, including the transport, search-tool schema and response projection from that release. It predates the discovery tools; use `tools/list` and the current protocol documentation for the live contract. The two route files show the public and editorial entry points. These are byte-for-byte snapshots of the owning application files, with their original imports retained.

This repository is an inspectable adapter snapshot, not a standalone server distribution. The calendar API, editorial selection implementation, website framework and deployment infrastructure remain in the owning application. They are not bundled here. See [source provenance and integration boundaries](docs/SOURCE.md).

Registry version **1.0.2** adds this repository link. The deployed adapter still reports **1.0.1**; this registry metadata update does not change runtime behavior.

## Data and access limits

The public endpoint uses the same nationwide calendar for festivals, dance events and club nights as the website. This describes its inclusion policy, not independently measured coverage of every Dutch event. Source-review warnings remain unresolved unless supported by new evidence. Stored ticket status does not verify current prices, fees or stock; use the official ticket shop linked from the event page. A guestlist action or group membership does not confirm admission.

The editorial route excludes known campaigns, guestlists, List offers and detected promotional or affiliate content before filtering and pagination. It returns a restricted factual projection without ticket links, prices or artwork. Canonical website pages are separate and may contain commercial navigation.

All three tools are read-only. They do not buy tickets, register guests, send messages or modify the calendar. This repository does not grant rights to event artwork, source material or event data.

[Usage terms](https://thelistaccess.nl/gebruiksvoorwaarden) · [Privacy](https://thelistaccess.nl/privacy)
