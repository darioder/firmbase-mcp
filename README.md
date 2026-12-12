# Firmbase MCP Server — Swiss Company Formation (AG & GmbH)

Remote Model Context Protocol (MCP) server for checking Swiss AG and GmbH formations against Firmbase's Swiss corporate law rule set (CO / HRegV) and handing them over into the Firmbase formation wizard.

- **MCP endpoint (Streamable HTTP, no API key):** `https://www.firmbase.ch/api/mcp`
- **OpenAPI 3.1 specification:** `https://www.firmbase.ch/api/v1/formation/openapi.json`
- **Case format JSON Schema:** `https://www.firmbase.ch/api/v1/formation/schema`
- **Documentation:** `https://www.firmbase.ch/en/mcp` (German: `https://www.firmbase.ch/de/mcp`)

## Tools

| Tool | Read-only | Purpose |
|---|---|---|
| `get_formation_schema` | Yes | Returns the Firmbase case format (`firmbase.fallformat.gruendung`, version 0, depths `CHECK` and `STRUKTUR`), JSON Schema, field descriptions (DE/EN), and an example case. |
| `check_company_name` | Yes | First check whether an AG or GmbH name is clearly distinct from registered names in Zefix (CO 951). The cantonal commercial register office decides bindingly. |
| `get_formation_pricing` | Yes | Current AG and GmbH formation prices in CHF excl. VAT. Notary fees are included; commercial register office fees and bank charges are not included. Prices become binding only with the order. |
| `check_formation` | Yes | Evaluates a formation case (`CHECK` or `STRUKTUR`) and returns the route (`SELF_SERVICE`, `REVIEW`, `ASSISTED`), findings with legal basis, current price, and expected documents. |
| `create_formation_handoff` | No (creates one-time link) | Creates a one-time link valid for two hours (`#t=<token>`) that opens the pre-filled case in the Firmbase wizard, where the user enters personal data and places the order. |

## Privacy & Scope

- **No personal data in MCP requests:** The schema accepts only depths `CHECK` and `STRUKTUR`. Names, dates of birth, addresses, and IDs of persons are rejected by the server and entered only in the Firmbase wizard after hand-over.
- **One-time hand-over link:** The token is passed in the URL fragment (`#t=`), stored for at most two hours, and deleted atomically on first open or expiry.
- **Scope:** Swiss AG and GmbH formations. Legal documents are generated in the Firmbase dossier only after a binding order.

## Client Configuration

### Claude (Web / Desktop)
Add a custom connector with URL `https://www.firmbase.ch/api/mcp` (no authentication).

### Claude Code
```bash
claude mcp add --transport http firmbase https://www.firmbase.ch/api/mcp
```

### Cursor / Generic `mcp.json`
```json
{
  "mcpServers": {
    "firmbase": {
      "url": "https://www.firmbase.ch/api/mcp"
    }
  }
}
```

## Operator

Firmbase is operated by Henosis Ventures GmbH, Lindenstrasse 8, 6340 Baar, Switzerland (UID CHE-322.157.539).
Contact: hello@firmbase.ch · Privacy: https://www.firmbase.ch/datenschutz · Terms: https://www.firmbase.ch/agb
