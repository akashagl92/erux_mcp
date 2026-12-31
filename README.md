# ERUX Astrology & Ephemeris MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-akashagl92-erux-mcp-92c0e042/badge.svg)](https://www.tensorblock.co/mcp/servers/github-akashagl92-erux-mcp-92c0e042)

[![MCPRush](https://img.shields.io/badge/MCPRush-Listed-blueviolet)](https://mcprush.com/akashagl92/erux-astrology-ephemeris-engine-mcp)
[![Glama](https://img.shields.io/badge/Glama-MCP%20Connector-10b981)](https://glama.ai/mcp/connectors/io.github.akashagl92/erux-astrology)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.akashagl92%2Ferux--astrology-blue?logo=github)](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.akashagl92%2Ferux-astrology/versions/latest)
[![Transport](https://img.shields.io/badge/Transport-Streamable%20HTTP%20SSE-success)](#quickstart-adding-to-your-mcp-client)
[![Version](https://img.shields.io/badge/Version-2.1.1-brightgreen)](#)
[![Discord](https://img.shields.io/badge/Discord-%23dev--chat-5865F2?logo=discord&logoColor=white)](https://discord.gg/sP4sHzRjT)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

The official **Model Context Protocol (MCP)** server for [ERUX](https://erux.ai) — the high-precision astronomical ephemeris and dual-zodiac astrology intelligence engine.

Connect **Google Gemini**, **ChatGPT**, **Claude.ai**, **Perplexity**, **Claude Desktop**, **Claude Code**, **Cursor**, **Windsurf**, **Open-WebUI**, **LibreChat**, or autonomous agent frameworks directly to deterministic astrological calculations without compiling C ephemeris libraries or running local Python background processes.

---

## Key Capabilities

- **High-Precision Ephemeris Calculations**: Sub-arcsecond planetary coordinates for Sun, Moon, Mars, Mercury, Jupiter, Venus, Saturn, Rahu, Ketu, Uranus, Neptune, Pluto, and Chiron.
- **Hybrid Insight Model (Dual-Zodiac Decoupling)**: Simultaneously evaluates Western Tropical (psychological and temperamental wiring) alongside Vedic Sidereal Lahiri (karmic timing and Dasha epochs) with explicit `coordinate_system` labels and zero mixed sign/Nakshatra objects.
- **Dual-Zodiac Synastry & Kundli Matching (Romantic & Non-Romantic)**: Deterministic Tropical + Sidereal cross-aspects, house overlays, Bidirectional Tara Bala, calibrated multi-bond compatibility across 6 relationship categories (`romantic`, `cofounder`, `parent_child`, `sibling`, `family_inlaw`, `friendship`, plus neutral non-marital default), and optional romantic 36-Guna Ashtakoota & Manglik audit (`Tier C` / `prior_retained`, zero LLM inference).
- **Tropical vs. Sidereal Ayanamsha Diff**: Exact birth-epoch Lahiri Chitrapaksha precession sign-shift table across all 13 bodies and angles, shifted Big Three flags, and Moon Nakshatra/Pada.
- **120-Year Parashara Vimshottari Timeline**: Unified Mahadasha, Antardasha, and Pratyantardasha hierarchy with identical cumulative-offset date boundaries across `calculate_chart` and `calculate_dasha`.
- **Real-Time Transit Horoscopes**: Continuous tracking of planetary transits against natal chart cusps with structured transit aspect predictions.
- **Conflict-Free Topocentric 24-Hora & Muhurta Engine**: Dynamic planetary hours (Horas) tied to local solar sunrise and sunset, plus Rahu Kaal conflict exclusion (`rahu_kaal_conflict_free`), clock-hour phase labels, chronologically sorted `executive_day_plan`, and Abhijit/Brahma Muhurtas.
- **Sidereal Divisional Placements (`D6` / `D9` / `D10`)**: Canonical Parashari Shashtamsha, Navamsha, and Dashamsha tables seeded strictly from Sidereal Lahiri positions (`varga_placement_table` in `get_interpretation`).
- **Classical Vedic Yoga Detection**: Algorithmic identification of Raja, Dhana, Pancha Mahapurusha, and Gaja Kesari yogas with planetary trigger explanations.
- **Interactive Visual Wheel Generation**: Tools automatically return interactive visual chart wheel URLs (`https://erux.ai/chart?id=...`) and rendered PNG previews.

---

## MCP Endpoints, Registries & Direct Setup Links

| Resource | Endpoint / Direct Link | Purpose |
| :--- | :--- | :--- |
| **Remote MCP Server** | `https://api.erux.ai/mcp` | Production Streamable HTTP endpoint for IDEs, AI assistants, and MCP SDKs |
| **Google Gemini** | [Open Gemini Connected Apps](https://gemini.google.com/customize/connectors) | Click **+ Custom**, paste `https://api.erux.ai/mcp`, set Authentication to **None** |
| **ChatGPT** | [Open ChatGPT Plugins](https://chatgpt.com/plugins) | Click **Add** (top-right), paste `https://api.erux.ai/mcp` into **Server URL**, set Auth to **No Auth**, and click **Create as a plugin** |
| **Claude.ai Web** | [Open Claude.ai Connectors](https://claude.ai/settings/connectors) | Click **+** -> **Add custom connector**, paste `https://api.erux.ai/mcp`, and click **Add** |
| **Perplexity** | [Open Perplexity Plugins](https://www.perplexity.ai/computer/plugins) | Click **+ Add custom** -> **Import plugin from GitHub**, and paste `https://github.com/akashagl92/erux_mcp` |
| **Developer Documentation** | [erux.ai/developers/mcp](https://erux.ai/developers/mcp) | Interactive 1-click setup guides, live tool schema inspector, and prompt playbook |
| **Official MCP Registry** | [View on MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.akashagl92%2Ferux-astrology/versions/latest) | Official Model Context Protocol registry manifest (`io.github.akashagl92/erux-astrology`) |
| **Glama** | [View on Glama](https://glama.ai/mcp/connectors/io.github.akashagl92/erux-astrology) | Glama MCP Connector directory card, tool schema explorer, and client configs |
| **MCPRush** | [View on MCPRush](https://mcprush.com/akashagl92/erux-astrology-ephemeris-engine-mcp) | Curated global MCP directory listing and client configurations |
| **Developer Support** | [Discord `#dev-chat`](https://discord.gg/sP4sHzRjT) | Direct engineering support, bug reports, and MCP integration assistance |
| **ERUX Web Engine** | [erux.ai](https://erux.ai) | Interactive natal, transit, and divisional (D1–D60) chart viewer for `chart_ui_url` outputs |

---

## Quickstart: Adding to Your MCP Client

ERUX runs as a **remote Streamable HTTP (SSE) server** at `https://api.erux.ai/mcp`. No local package installation, `pip install`, or `npx` compilation is required.

### 1. Google Gemini (Web & Mobile)
1. Open **[Gemini Connected Apps](https://gemini.google.com/customize/connectors)** and click **+ Custom** in the top-right corner.
2. Paste `https://api.erux.ai/mcp`, name it **ERUX Astrology** with Authentication set to **None**, and click **Save**.

---

### 2. ChatGPT (Custom MCP Plugin)
1. Open **[ChatGPT Plugins](https://chatgpt.com/plugins)** and click **Add** in the top-right corner to open **Add custom MCP server**.
2. Set **Name** to **ERUX Astrology**, paste `https://api.erux.ai/mcp` into **Connection (Server URL)**, and change **Authentication** from `OAuth` to **No Auth**.
3. Check **I understand and want to continue** and click **Create as a plugin**.

---

### 3. Claude.ai (Web & Mobile) & Claude Desktop

**Claude.ai Web & Mobile:**
1. Open **[Claude.ai Connectors](https://claude.ai/settings/connectors)** (or **Customize -> Connectors**).
2. Click **+** -> **Add custom connector**, paste `https://api.erux.ai/mcp`, name it **ERUX Astrology**, and click **Add**.

**Claude Desktop (`claude_desktop_config.json`):**
* **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
* **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "erux-astrology": {
      "url": "https://api.erux.ai/mcp"
    }
  }
}
```

> **Using with `mcp-remote` (optional stdio bridge):**
> If your client strictly requires a `stdio` process:
> ```json
> {
>   "mcpServers": {
>     "erux-astrology": {
>       "command": "npx",
>       "args": ["-y", "mcp-remote", "https://api.erux.ai/mcp"]
>     }
>   }
> }
> ```

---

### 4. Perplexity (1-Click GitHub Plugin Import)
1. Open **[Perplexity Plugins](https://www.perplexity.ai/computer/plugins)** and click **+ Add custom** in the top-right corner.
2. Select **Import plugin from GitHub** and paste `https://github.com/akashagl92/erux_mcp`.
3. Perplexity automatically imports `plugin.json`, the remote HTTP `mcp.json` (`https://api.erux.ai/mcp`), and the `erux-astrology` skill bundle.

---

### 5. Claude Code CLI (Direct Vendor HTTP)
Register ERUX directly in Claude Code with zero third-party proxy dependencies:

```bash
claude mcp add --transport http erux https://api.erux.ai/mcp
```

---

### 6. Cursor & VS Code
Add to `.cursor/mcp.json` (Cursor Settings > Features > MCP) or `.vscode/mcp.json`:

```json
{
  "mcpServers": {
    "erux-astrology": {
      "url": "https://api.erux.ai/mcp"
    }
  }
}
```
*(1-click IDE deep links for Cursor and VS Code are also available on [erux.ai/developers/mcp](https://erux.ai/developers/mcp).)*

---

### 7. Windsurf (Codeium)
Add to your `mcp_config.json`:

```json
{
  "mcpServers": {
    "erux-astrology": {
      "serverUrl": "https://api.erux.ai/mcp"
    }
  }
}
```

---

### 8. Open-WebUI & LibreChat
Navigate to **Admin Panel > Settings > Tools / MCP** and register the remote SSE endpoint:
- **Server Name**: `erux-astrology`
- **Server URL**: `https://api.erux.ai/mcp`
- **Transport**: `sse` / `streamable-http`

---

### 9. Python / LangChain / CrewAI Agents

```python
import asyncio
from mcp.client.session import ClientSession
from mcp.client.streamable_http import streamablehttp_client

async def run_astrology_agent():
    async with streamablehttp_client("https://api.erux.ai/mcp") as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()

            # List available tools
            tools = await session.list_tools()
            print([tool.name for tool in tools.tools])

            # Calculate birth chart
            result = await session.call_tool("calculate_chart", {
                "date": "1992-10-14",
                "time": "14:30",
                "city": "Austin, Texas",
                "system": "hybrid"
            })
            print(result)

asyncio.run(run_astrology_agent())
```

---

## Tool Catalog

ERUX exposes 8 deterministic tools to the host model (zero server-side LLM inference, with `ResearchEvidenceStore` Tier A/B/C epistemic provenance):

### 1. `calculate_chart`
*Calculates personal birth charts or national mundane charts.*
- **Arguments**:
  - `date` (*string*, YYYY-MM-DD): Birth date or national founding date.
  - `time` (*string*, HH:MM): 24-hour birth time (defaults to `12:00` solar noon if unknown).
  - `city` (*string*): City of birth or founding.
  - `country` (*optional string*): Country to disambiguate city name.
  - `system` (*optional string*): `'hybrid'` (default), `'vedic'`, or `'western'`.
- **Outputs**: Exact planetary longitudes, retrogrades, nakshatras, house cusps, priority-ranked natal aspects (`priority_rank`), Pareto-pruned `ranked_discovery_anchors` (Tier A/B/C only, Tier D excluded, IP-shielded), active Dasha cycle, and interactive `chart_ui_url`.

### 2. `get_horoscope`
*Generates transit horoscopes, daily 24-Hora planetary hours, and transit aspect predictions.*
- **Arguments**:
  - `birth_date` (*string*, YYYY-MM-DD): User's natal birth date.
  - `birth_city` (*string*): Natal birth city.
  - `birth_time` (*optional string*, default `'12:00'`): Natal birth time.
  - `current_city` (*optional string*): Relocated city for local topocentric horizon.
  - `cadence` (*optional string*): `'daily'` (Horas & Panchang), `'weekly'`, `'monthly'`, `'yearly'` (Solar Return).
  - `target_date` (*optional string*): Future target forecast date.
- **Outputs**: Real-world strategic guidance, topocentric 24-Hora schedule, Rahu Kaal, transit predictions, and interactive transits wheel link.

### 3. `calculate_dasha`
*Computes the 120-year Parashara Vimshottari planetary timeline.*
- **Arguments**:
  - `date` (*string*, YYYY-MM-DD): Natal birth date.
  - `time` (*string*, HH:MM): 24-hour birth time.
  - `city` (*string*): Birth city.
  - `target_date` (*optional string*): Target date to inspect active sub-periods.
- **Outputs**: 120-year Mahadasha timeline with full Antardasha and Pratyantardasha start and end dates.

### 4. `get_yogas`
*Identifies classical Vedic yogas and active planetary formations.*
- **Arguments**:
  - `date` (*string*, YYYY-MM-DD): Natal birth date.
  - `time` (*string*, HH:MM): 24-hour birth time.
  - `city` (*string*): Birth city.
- **Outputs**: Detected yogas (Raja, Dhana, Gajakesari, Mahapurusha), strength assessments, and planetary triggers.

### 5. `ask_astrology_guidance`
*Contextual life pillar synthesis grounded in house significations and Karakas.*
- **Arguments**:
  - `question` (*string*): The user's life question (e.g. career pivot, relocation timing).
  - `date` (*optional string*, YYYY-MM-DD): Natal birth date for personalized house and Dasha evaluation.
  - `time` (*optional string*, HH:MM, default `'12:00'`): Natal birth time.
  - `city` (*optional string*): Natal birth city for personalized chart grounding.
- **Outputs**: Grounded astrological framework guidance with relevant house, active Dasha, and Karaka analysis.

### 6. `get_interpretation`
*Comprehensive deep-dive analysis across canonical life pillars.*
- **Arguments**:
  - `topic` (*optional string*, default `'career_and_vocation'`): Canonical life pillar topic (e.g. `'career_and_vocation'`, `'love_and_relationships'`, `'wealth_and_finances'`, `'health_and_vitality'`).
  - `date` (*string*, YYYY-MM-DD): Natal birth date.
  - `time` (*optional string*, HH:MM, default `'12:00'`): Natal birth time.
  - `city` (*string*): Natal birth city.
  - `current_city` (*optional string*): Relocated city for topocentric transit context.
  - `system` (*optional string*, default `'hybrid'`): `'hybrid'`, `'vedic'`, or `'western'`.
- **Outputs**: Detailed analysis combining natal placements, Pareto-pruned `ranked_discovery_anchors` (Tier A/B/C only, Tier D excluded, IP-shielded), dasha cycles, and transit influences.

### 7. `calculate_synastry`
*Deterministic dual-zodiac synastry, cross-chart aspects, house overlays, multi-bond calibrated P1–P4 scores, and optional romantic 36-Guna Ashtakoota & Manglik audit.*
- **Arguments**:
  - `person_a_date`, `person_a_city`, `person_b_date`, `person_b_city` (*required strings*): Birth dates (YYYY-MM-DD) and cities.
  - `person_a_time`, `person_b_time` (*optional strings*, default `'12:00'`): 24-hour birth times.
  - `system` (*optional string*, default `'hybrid'`): `'hybrid'`, `'vedic'`, or `'western'`.
  - `relationship_category` (*optional string*): `'romantic'`, `'cofounder'`, `'parent_child'`, `'sibling'`, `'family_inlaw'`, or `'friendship'`. Omit for neutral non-marital interpersonal mode.
  - `include_dashas` (*optional boolean*, default `true`): Attach each person's active Vimshottari MD/AD/PD summary.
- **Outputs**: Tropical & Sidereal cross-aspects, Whole-Sign house overlays, Lunar Temperament & Bidirectional Tara Bala, optional 36-Guna Ashtakoota / multi-bond scores (explicitly tagged Tier C / `prior_retained`), and Tier B/C individual research anchors.

### 8. `compare_zodiac_systems`
*Exact deterministic Tropical (Western) vs. Sidereal (Vedic Lahiri Chitrapaksha) shift table.*
- **Arguments**:
  - `date` (*string*, YYYY-MM-DD), `city` (*string*), `time` (*optional string*, default `'12:00'`), `country` (*optional string*).
- **Outputs**: Birth-epoch Lahiri ayanamsha, 13-body Tropical vs. Sidereal comparison table, Big Three shift flags, and Moon Nakshatra/Pada.

---

## Input Normalization & Birth-Time Transparency

All personal tools automatically normalize common date and time inputs — including ISO timestamps (e.g. `1992-03-26T11:24:00Z`), written month names (e.g. `March 26, 1992`), unambiguous `DD/MM/YYYY` or `MM/DD/YYYY` dates, 12-hour `AM/PM` times, trailing `:SS` / timezone suffixes, and comma-separated city strings (e.g. `Dallas, Texas, USA`). Ambiguous numeric dates (both values ≤ 12) are intentionally not swapped.

When a personal query omits birth time (or supplies `"unknown"` / `"noon"`), ERUX defaults to `12:00` (Solar Noon) and returns `birth_time_confirmation` detailing precision compromises (Ascendant/house cusps shifting ~1 sign/2h, Moon Nakshatra/Ashtakoota/Tara Bala/Dasha boundaries shifting ~0.55°/hr, and D9/D10/D12 Vargas) alongside a pre-filled `rectification_url` linking to the free [ERUX Birth Time Rectification Calculator](https://erux.ai/birth-time-rectification) (Tier C classical estimate; official hospital/civil birth records remain the gold standard).

---

## Example Prompts

Ask your MCP-connected model:

- "What is my current Vimshottari Mahadasha and Antardasha? Born October 14, 1992 at 2:30 PM in Austin, Texas."
- "Show my complete birth chart wheel and calculate my Vedic yogas."
- "Compare romantic synastry and 36-Guna Ashtakoota matching between 1990-07-12 19:20 Austin and 1994-06-15 10:30 Mumbai."
- "Compare my Western Tropical vs. Vedic Sidereal (Lahiri) placements for 1992-03-26 11:24 in Rairangpur, India."
- "What are the best astronomical Horas for business negotiations today in London?"
- "Calculate the national mundane chart for France and summarize its key planetary placements."
- "I am planning a career transition next month. Based on my natal placements, what planetary transits are active?"

---

## Security & Architecture

- **Hosted Remote Endpoint**: All astronomical calculations execute on secure, hardened ERUX cloud infrastructure (`api.erux.ai`).
- **No Local Code Execution**: Connecting to ERUX does not execute arbitrary binaries or scripts on your local machine.
- **Zero API Keys Required**: The public MCP endpoint requires no authentication or upfront API keys for standard queries.
- **Read-Only & Idempotent**: All tools are annotated as read-only and idempotent, ensuring safe execution within enterprise agent workflows.

---

## Resources & Links

- **Remote MCP Endpoint**: `https://api.erux.ai/mcp`
- **Developer MCP Documentation**: [https://erux.ai/developers/mcp](https://erux.ai/developers/mcp)
- **Official MCP Registry**: [Registry Manifest](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.akashagl92%2Ferux-astrology/versions/latest)
- **Glama Directory**: [Glama MCP Connector](https://glama.ai/mcp/connectors/io.github.akashagl92/erux-astrology)
- **MCPRush Directory**: [MCPRush Listing](https://mcprush.com/akashagl92/erux-astrology-ephemeris-engine-mcp)
- **Developer Support (`#dev-chat`)**: [Join Discord `#dev-chat`](https://discord.gg/sP4sHzRjT)
- **ERUX Web Platform**: [https://erux.ai](https://erux.ai)

---

## License

This repository and its configuration schemas are licensed under the [MIT License](LICENSE).
Calculations and data provided via the ERUX API are subject to the [ERUX Terms of Service](https://erux.ai/terms).
