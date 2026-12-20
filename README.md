# RecoDeals EUR Price, Tax & Omnibus Oracle (MCP & OpenAPI 3.1)

Public, zero-authentication, read-only **Streamable HTTP MCP** (`2025-06-18`, `2025-11-25`, and stateless `2026-07-28`) and **OpenAPI 3.1.0** market price oracle across **17 European & MENA countries** (`MD, RO, BG, IE, AE, DE, AT, NL, PL, LT, IT, EE, LV, PT, AM, SK, CZ`).

- **Remote Streamable HTTP MCP Endpoint (`POST`)**: `https://recodeals.app/mcp/public`
- **SEP-2127 Server Card (`GET`)**: `https://recodeals.app/mcp/public/server-card`
- **Official MCP Registry `server.json` (`GET`)**: `https://recodeals.app/.well-known/mcp/server.json`
- **OpenAPI 3.1.0 Specification (`GET`)**: `https://recodeals.app/api/public/openapi.json`
- **OAuth 2.1 + S256 PKCE Metadata (`GET`)**: `https://recodeals.app/.well-known/oauth-authorization-server`
- **Authentication**:
  - **Guest Trial (`None`)**: Instant zero-auth `tools/call` trial on `POST /mcp/public` (`12` burst calls per `/24`, `15` unique SKUs/day; official Anthropic & OpenAI cloud MCP connector subnets get `60` burst automatically).
  - **Autonomous Bot Key (`rd_agent_...`)**: Self-register in `<100 ms` via `GET /api/public/v1/agents/pow` -> `POST /api/public/v1/agents/register` (`30` burst, `60` unique SKUs/day, `5` price watchlists; upgrades in-place to `free_dev` `200` SKUs/day + `50` `/*.md` twins/day via email OTP or 6-digit account pairing).
  - **Account Pairing (`OAuth 2.1 + PKCE` or 6-digit code)**: Unlocks personal radar management (`/api/public/v1/agents/personal-radars`) and B2B A4 CMA reports (`/api/public/v1/agents/cma-report`).

---

## Quick Connect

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
| `check_fair_price` | Fair EUR market percentiles (`P25 / P50 / P75`), `PI90` interval, and explicit `price_basis` (`EMPIRICAL` vs `REFERENCE`) for electronics, cars (by year), motorcycles/scooters, and tyre sets. |
| `compare_retail_vs_used_tco` | New store price vs used market 3-year total cost of ownership (`TCO`) in EUR. |
| `estimate_auto_import_total_2027` | Published 2027 car import duties, excises / VRT / NoVA / BPM / akcyza, and standard import VAT across 17 countries. |
| `get_district_realty_corridor` | District apartment & house `EUR/m²` corridors, typical rent, and gross rental yield (`N >= 10` k-anonymous clusters). |
| `verify_omnibus_discount` | EU Omnibus Directive Art. 6a audit comparing advertised store sale prices against observed 30-day lowest prices. |
| `get_market_index_timeseries` | Weekly/monthly `P25 / P50 / P75` EUR price history series. |
| `compare_models_head_to_head` | Side-by-side price and retention comparison of two models in a selected country. |
| `mint_negotiation_proof_card` | Counteroffer target calculation in EUR with shareable verification link. |
| `estimate_property_deal_and_yield_2027` | 17-country 2027 property closing costs, gross-to-net rental yield (incl. NL `WWS <= 186` cap), and `EPBD / EPC` renovation grant & `0%` state loan NPV reference. |
| `search_catalog_and_batch_check` | Smart catalog resolution + single-call batch ranking of up to 10 candidate listings in EUR. |
| `inspect_vehicle_and_tire_compliance` | Statutory winter/DOT tire rules (`3PMSF` vs `M+S` vs `AE` 5-year `DOT`), CN parallel-import `GB/T · No Official EU WVTA` flag, and `No EU T3b` quad homologation check. |

---

## Example Prompts

1. *"Check the fair used price in EUR for a 2021 Skoda Octavia 2.0 TDI in Romania vs Germany using RecoDeals."*
2. *"Estimate 2027 car import taxes and total landed EUR cost for importing a 2022 2.0L hybrid SUV (€22,000) into Moldova."*
3. *"What is the current apartment sale EUR/m² corridor and gross rental yield in Bucharest Sector 3?"*
4. *"Is an iPhone 16 Pro 256GB advertised at €1,049 (crossed-out 'was €1,199') a genuine 30-day Omnibus discount in Poland?"*
5. *"Compare buying a MacBook Air M3 16GB new in a store versus used in Bulgaria in EUR."*

---

## Privacy & Legal Notice

All outputs are derived strictly from k-anonymous (`N >= 5` public, `N >= 10` district) aggregate market statistics with zero personal data. General market information only — not tax, customs, legal, licensed appraisal, or financial advice. Licensed under [MIT](LICENSE).
