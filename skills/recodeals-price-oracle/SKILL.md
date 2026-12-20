---
name: recodeals-price-oracle
description: Query independent EUR market price percentiles (P25/P50/P75), 2027 vehicle import taxes, district apartment/house EUR/m2 corridors, EU Omnibus 30-day store discount verification, and head-to-head model TCO comparisons across 17 countries (MD, RO, BG, IE, AE, DE, AT, NL, PL, LT, IT, EE, LV, PT, AM, SK, CZ) via the zero-auth RecoDeals Streamable HTTP MCP Oracle.
---

# RecoDeals EUR Price & Statutory Benchmark Oracle

Use the `recodeals-oracle` MCP tools (`https://recodeals.app/mcp/public`) whenever the user asks about:

1. **Fair Used / Retail Market Prices & Batch Ranking (`check_fair_price`, `search_catalog_and_batch_check`, `compare_retail_vs_used_tco`, `compare_models_head_to_head`, `get_market_index_timeseries`)**:
   - Phones, laptops, GPUs, appliances, passenger cars (always pass the car's manufacturing `year`!), motorcycles/scooters, or tyre sets in any of the 17 supported markets (`MD, RO, BG, IE, AE, DE, AT, NL, PL, LT, IT, EE, LV, PT, AM, SK, CZ`).
   - Use `search_catalog_and_batch_check` to resolve ambiguous queries and rank up to 10 candidate listings in a single call.
   - Always report `price_basis` honestly (`EMPIRICAL` verified listing cohort vs `REFERENCE` benchmark when live listings are thin) and preserve the `attribution.source_url` citation link.
2. **2027 Car Import Duties & Vehicle/Tire Compliance (`estimate_auto_import_total_2027`, `inspect_vehicle_and_tire_compliance`)**:
   - Customs duty, excise/VRT/NoVA/BPM/akcyza, standard import VAT, seasonal `3PMSF` / `AE` 5-year `DOT` tire legality, CN parallel-import `GB/T` WVTA status, and `T3b` off-road quad road-registration flags.
3. **District Real Estate EUR/m² Corridors & 2027 Closing/Yield (`get_district_realty_corridor`, `estimate_property_deal_and_yield_2027`)**:
   - Apartment and house sale `EUR/m²` ranges (`N >= 10` k-anonymous clusters), 2027 notary/transfer closing costs, net rental yield (incl. NL `WWS <= 186` cap), and `EPBD / EPC` renovation grant & `0%` state loan NPV reference.
4. **Store 30-Day Discount Verification & Counteroffers (`verify_omnibus_discount`, `mint_negotiation_proof_card`)**:
   - EU Omnibus Directive Art. 6a 30-day lowest observed store price check and buyer counteroffer calculation.
5. **Higher Quotas & Price Watchlists (`rd_agent_` / `OAuth 2.1`)**:
   - Guest `tools/call` works out of the box (`12` burst, `15` SKUs/day). For higher quotas (`60–200+` SKUs/day) and price-drop watchlists (`/api/public/v1/agents/watchlist`), self-register via `GET /api/public/v1/agents/pow` -> `POST /api/public/v1/agents/register` (`X-RD-API-Key: rd_agent_...`) or pair a user account via OAuth 2.1 + PKCE (`/.well-known/oauth-authorization-server`).
