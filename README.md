# The Local Swell — Live Local Events MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-velerian-inc-the-local-swell-mcp-09b8c53c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-velerian-inc-the-local-swell-mcp-09b8c53c)


[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.thelocalswell%2Fevents-0B6E66?style=flat-square)](https://registry.modelcontextprotocol.io/v0.1/servers?search=thelocalswell)
[![The Local Swell MCP connector](https://glama.ai/mcp/connectors/com.thelocalswell/events/badges/score.svg)](https://glama.ai/mcp/connectors/com.thelocalswell/events)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP-0F172A?style=flat-square)](https://thelocalswell.com/api/mcp)
[![Auth](https://img.shields.io/badge/Auth-None%20(Public%20Read--Only)-10B981?style=flat-square)](https://thelocalswell.com/.well-known/mcp/server-card.json)
[![Coverage](https://img.shields.io/badge/Metros-42%20US%20%26%20GCC%20Cities-D95D24?style=flat-square)](https://thelocalswell.com/)

A free, public, read-only **Model Context Protocol (MCP)** server serving continuously verified, deduplicated upcoming local events across **42 United States and Arabian Gulf (GCC) metros** — concerts, live music, arts & theater, family outings, food & drink, business/tech meetups, sports, markets, outdoors, and public library programs.

Refreshed every **2 hours** directly from official venue, museum, park, university, civic, and library calendars by [Velerian, PBC](https://velerian.ai). **Zero API keys. Zero ads. Direct official venue links.**

---

## Remote MCP Endpoint

| Property | Value |
| :--- | :--- |
| **Registry ID** | `com.thelocalswell/events` |
| **Glama Connector** | [glama.ai/mcp/connectors/com.thelocalswell/events](https://glama.ai/mcp/connectors/com.thelocalswell/events) |
| **Streamable HTTP URL** | `https://thelocalswell.com/api/mcp` |
| **Server Card (SEP-2127)** | `https://thelocalswell.com/.well-known/mcp/server-card.json` |
| **Discovery Manifest** | `https://thelocalswell.com/.well-known/mcp.json` |
| **Authentication** | None (public, read-only) |
| **Protocol Versions** | `2025-03-26`, `2024-11-05` |

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http the-local-swell https://thelocalswell.com/api/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "the-local-swell": {
      "url": "https://thelocalswell.com/api/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "the-local-swell": {
      "type": "http",
      "url": "https://thelocalswell.com/api/mcp"
    }
  }
}
```

### Claude Desktop / Windsurf (`mcp-remote` bridge)
```json
{
  "mcpServers": {
    "the-local-swell": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://thelocalswell.com/api/mcp"]
    }
  }
}
```

---

## Available MCP Tools (7), Resources (2) & Prompts (2)

### Tools
| Tool | Description | Key Parameters |
| :--- | :--- | :--- |
| `list_metros` | List all 42 active US & Arabian Gulf metros with live event counts, timezones, and feed URLs | `region` (`all` \| `us` \| `gcc`) |
| `search_events` | Search upcoming verified events in any metro by keyword, timeframe, lane, neighborhood, or price | `metro`, `q`, `timeframe`, `lane`, `neighborhood`, `freeOnly`, `indoorOnly`, `outdoorOnly`, `limit` |
| `get_weekend_guide` | Get a structured upcoming weekend guide (Fri–Sun in US; Thu–Sat / Thu–Sun in GCC) | `metro`, `freeOnly`, `lane`, `limit` |
| `get_event_details` | Fetch full verified metadata, provenance links, venue coordinates, and `.ics` export for an event slug | `slug` |
| `get_venue_schedule` | List upcoming shows and calendar feeds for any canonical venue | `metro`, `venue` |
| `find_nearby_events` | Spatial radius search around any latitude/longitude across all active metros | `lat`, `lng`, `radiusMiles`, `freeOnly`, `limit` |
| `compare_metros` | Compare 2–6 metros side-by-side by live event volume, free-event ratio, weekend density, and top categories | `metros` |

### Resources
- `localswell://metros` — full JSON directory of all 42 active US & GCC metros.
- `localswell://insights` — live cross-metro cultural benchmarks (total events, free-event ratios, weekend density, and top categories across all 42 metros).

### Prompts
- `plan_weekend_itinerary` — guided workflow to plan a curated Fri–Sun (US) or Thu–Sat (GCC) weekend itinerary for any metro & vibe.
- `find_free_family_weekend` — guided workflow to find verified free family-friendly and library events in any metro this weekend.

---

## Example Prompts

- *"What free live music or outdoor events are happening in Des Moines this weekend?"*
- *"Compare live event density and free-event ratios across Austin, Nashville, and Denver."*
- *"Build a Friday night date-night itinerary in Austin under $30."*
- *"What's happening tonight in Dubai near Downtown or Al Quoz?"*
- *"Find family-friendly indoor events in Minneapolis tomorrow."*
- *"What's coming up next week at First Avenue or Wooly's?"*

---

## Coverage — 42 Active Metros

- **United States (35):** Cedar Rapids & Iowa City, Dallas–Fort Worth, Greater Atlanta, Greater Austin, Greater Boston, Greater Chicago, Greater Cincinnati, Greater Columbus, Greater Denver, Greater Des Moines, Greater Grand Rapids, Greater Indianapolis, Greater Kansas City, Greater Las Vegas, Greater Lincoln, Greater Los Angeles, Greater Madison, Greater Miami, Greater Milwaukee, Greater Nashville, Greater New Orleans, Greater Omaha, Greater Philadelphia, Greater Phoenix, Greater Portland, Greater San Diego, Greater Seattle, Greater Sioux Falls, Greater St. Louis, New York City, Northwest Arkansas, Quad Cities, San Francisco Bay Area, Twin Cities, Washington, D.C.
- **Arabian Gulf / GCC (7, English + Arabic RTL):** Abu Dhabi, Bahrain (Manama), Doha, Dubai, Jeddah, Muscat, Riyadh

---

## Companion Open Discovery & Data Surfaces

- **Live Cultural Benchmarks & Index:** [https://thelocalswell.com/insights](https://thelocalswell.com/insights) ([JSON API](https://thelocalswell.com/api/insights))
- **Borderless Live Map:** [https://thelocalswell.com/map](https://thelocalswell.com/map) ([Spatial API](https://thelocalswell.com/api/events/map))
- **OpenAPI 3.1 Spec:** [https://thelocalswell.com/api/openapi.json](https://thelocalswell.com/api/openapi.json)
- **LLM Context Files:** [https://thelocalswell.com/llms.txt](https://thelocalswell.com/llms.txt) · [https://thelocalswell.com/llms-full.txt](https://thelocalswell.com/llms-full.txt)
- **RSS / JSON Feed / Webcal `.ics`:** `https://thelocalswell.com/<metro>/feed.xml` · `feed.json` · `calendar.ics`
- **Embeddable Event Widgets:** [https://thelocalswell.com/embed?metro=dsm&preview=1](https://thelocalswell.com/embed?metro=dsm&preview=1)

---

Built and maintained by **[Velerian, PBC](https://velerian.ai)** · [hello@thelocalswell.com](mailto:hello@thelocalswell.com)