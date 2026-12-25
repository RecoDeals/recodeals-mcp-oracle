# RecoDeals EUR Price, Tax & Store Discount Oracle (MCP & OpenAPI 3.1)

Public, zero-authentication, read-only **Streamable HTTP MCP** (`2025-06-18`, `2025-11-25`, and stateless `2026-07-28`) and **OpenAPI 3.1.0** market price oracle across **17 European & MENA countries** (`MD, RO, BG, IE, AE, DE, AT, NL, PL, LT, IT, EE, LV, PT, AM, SK, CZ`).

- **Remote Streamable HTTP MCP Endpoint (`POST`)**: `https://recodeals.app/mcp/public`
- **SEP-2127 Server Card (`GET`)**: `https://recodeals.app/mcp/public/server-card`
- **Official MCP Registry `server.json` (`GET`)**: `https://recodeals.app/.well-known/mcp/server.json`
- **A2A v1.0 Agent Card (`GET`)**: `https://recodeals.app/.well-known/agent-card.json`
- **OpenAPI 3.1.0 Specification (`GET`)**: `https://recodeals.app/api/public/openapi.json`
- **OAuth 2.1 + S256 PKCE Metadata (`GET`)**: `https://recodeals.app/.well-known/oauth-authorization-server`
- **Authentication**:
  - **Zero-Auth (`None`)**: Instant `tools/call` on `POST /mcp/public` (`60` burst automatically for official Anthropic Claude, OpenAI ChatGPT, and Google Gemini Connected Apps subnets; `12` burst / `15` unique SKUs/day for direct guest IPs).
  - **Autonomous Bot Key (`rd_agent_...`)**: Self-register in `<100 ms` via `GET /api/public/v1/agents/pow` -> `POST /api/public/v1/agents/register` (`30` burst, `60` unique SKUs/day, `5` price watchlists; upgrades in-place to `free_dev` `200` SKUs/day + `50` `/*.md` twins/day via email OTP or 6-digit account pairing).
  - **Account Pairing (`OAuth 2.1 + PKCE` or 6-digit code)**: Unlocks personal radar management (`/api/public/v1/agents/personal-radars`) and B2B A4 CMA reports (`/api/public/v1/agents/cma-report`).

---

## Quick Connect

### Google Gemini (`gemini.google.com` Connected Apps)

1. Open **gemini.google.com** → **Settings & help** → **Connected Apps** → **Add a custom app** (or pick **RecoDeals** once listed).
2. Enter the Streamable HTTP MCP URL: `https://recodeals.app/mcp/public` (Authorization: **None**).

### Google Antigravity (`agy` / Antigravity IDE & App)

This repository includes a complete Antigravity plugin bundle (`plugin.json`, `mcp_config.json`, `assets/logo.svg`, and `skills/recodeals-price-oracle/SKILL.md`), or add directly to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "recodeals-oracle": {
      "url": "https://recodeals.app/mcp/public"
    }
  }
}
```

### Gemini CLI (`GEMINI.md` + `/price`, `/import-car`, `/discount`)

```bash
gemini extensions install https://github.com/RecoDeals/recodeals-mcp-oracle
```

Or register the Streamable HTTP server directly:

```bash
gemini mcp add --transport http --scope user recodeals-oracle https://recodeals.app/mcp/public
```

### Claude Desktop / Claude Code / Cursor / Grok Build

```json
{
  "mcpServers": {
    "recodeals-oracle": {
      "type": "http",
      "url": "https://recodeals.app/mcp/public"
    }
  }
}
```

### VS Code / GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "servers": {
    "recodeals-oracle": {
      "type": "http",
      "url": "https://recodeals.app/mcp/public"
    }
  }
}
```

### Zed (`settings.json`)

```json
{
  "context_servers": {
    "recodeals-oracle": {
      "url": "https://recodeals.app/mcp/public"
    }
  }
}
```

---

## 11 Read-Only Tools (`readOnlyHint: true`)

| Tool Name | Purpose |
| :--- | :--- |
| `check_fair_price` | Fair EUR market price ranges (`P25 / P50 / P75`), separated used vs new-sealed classifieds vs in-stock retail store prices, and explicit `price_basis` (`EMPIRICAL` vs `FAMILY_POOL` / `REFERENCE`) for electronics, cars (by year), motorcycles/scooters, and tyre sets. |
| `compare_retail_vs_used_tco` | Direct EUR and `%` comparison of buying new in a store (with published VAT rate and statutory warranty period) vs buying used, alongside comparable used listing prices. |
| `estimate_auto_import_total_2027` | Published 2026 & 2027 car import duties, excises / VRT / NoVA / BPM / akcyza, and standard import VAT across 17 countries. |
| `get_district_realty_corridor` | District apartment & house `EUR/m²` corridors, typical rent, and gross rental yield (`N >= 10` k-anonymous clusters). |
| `verify_omnibus_discount` | 30-day lowest observed store price check under national Omnibus rules (plus optional 0% BNPL APR decompilation). |
| `get_market_index_timeseries` | Weekly/monthly `P25 / P50 / P75` EUR price history series from observed listings. |
| `compare_models_head_to_head` | Side-by-side comparison of usual used price, lowest store price, listing count, and median observed days-to-sell for two models in a selected country. |
| `mint_negotiation_proof_card` | Counteroffer target calculation in EUR with a polite seller message and shareable verification link. |
| `estimate_property_deal_and_yield_2027` | 17-country 2027 property closing costs (notary, transfer tax, registry fees) and gross-to-net rental yield (incl. NL `WWS <= 186` cap). |
| `search_catalog_and_batch_check` | Smart catalog resolution + single-call batch ranking of up to 10 candidate offers in EUR. |
| `inspect_vehicle_and_tire_compliance` | Statutory winter/DOT tire rules (`3PMSF` vs `M+S` vs `AE` 5-year `DOT`), CN parallel-import `GB/T · No Official EU WVTA` flag, and `No EU T3b` quad homologation check. |

---

## Example Prompts

1. *"Is 700 EUR a fair price for a used iPhone 16 Pro 128GB in Germany?"*
2. *"What would it cost to import a 2021 Volkswagen Golf 1.5 TSI petrol (1,498 cc, 110 kW, 130 g/km CO2) bought in Germany for 17,000 EUR into Ireland, under the 2026 and 2027 rules?"*
3. *"What do apartments cost per square metre in the Botanica district of Chișinău, and what rent do they bring?"*
4. *"darwin.md in Moldova shows the iPhone 16 Pro 128GB at 1,050 EUR, crossed out from 1,250 EUR. Is this a real discount?"*
5. *"Compare these three offers for used phones in Germany and tell me which one is priced best: iPhone 16 128GB for 550 EUR, Samsung Galaxy S24 256GB for 500 EUR, Google Pixel 9 128GB for 480 EUR."*

---

## Privacy & Legal Notice

All outputs are derived strictly from k-anonymous (`N >= 5` public, `N >= 10` district) aggregate market statistics with zero personal data. General market information only — not tax, customs, legal, licensed appraisal, or financial advice. Licensed under [MIT](LICENSE).
