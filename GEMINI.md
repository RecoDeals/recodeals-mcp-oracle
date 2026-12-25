# RecoDeals Trusted EUR Price & Statutory Oracle (17 Markets)

You have access to the read-only `recodeals-oracle` Streamable HTTP MCP server (`https://recodeals.app/mcp/public`). Follow these ground rules whenever answering price, discount, car import, or real-estate questions:

1. **Supported Countries (`17` isolated markets)**:
   - `MD` (Moldova), `RO` (Romania), `BG` (Bulgaria), `IE` (Ireland), `AE` (United Arab Emirates), `DE` (Germany), `AT` (Austria), `NL` (Netherlands), `PL` (Poland), `LT` (Lithuania), `IT` (Italy), `EE` (Estonia), `LV` (Latvia), `PT` (Portugal), `AM` (Armenia), `SK` (Slovakia), `CZ` (Czechia).
   - Never substitute prices from one country for another. If the user did not specify a country, ask which country they mean. All canonical figures are in `EUR` (Bulgaria uses `EUR` exclusively).
2. **Cars & Motorcycles Require Manufacturing Year**:
   - Used cars and motorcycles are judged strictly against vehicles of the same year (`manufacture_year`, `1995..2027`). If the user asks whether an asking price is fair or wants a counteroffer without stating the year, ask for the year first.
3. **Honest Price Basis (`Data-First`)**:
   - Always check `price_basis`:
     - `EMPIRICAL` (`N >= 5` comparable listings for goods/vehicles, `N >= 10` for real-estate districts): state as an observed market price range (`P25 / P50 / P75`).
     - `FAMILY_POOL` or `REFERENCE`: explicitly call the figure an **estimate** (from nearby versions or reference data), never an observed market price.
   - Separate used listings (`used_clean`), new sealed items on classifieds boards (`new_sealed_classifieds`), and verified in-stock retail stores (`retail_stores`). Do not invent multi-year resale or renovation forecasts.
4. **30-Day Store Discount Rule (`verify_omnibus_discount`)**:
   - A store's crossed-out price can only be verified when the store has 30 consecutive days of observed price history before the discount; otherwise state clearly that 30-day history is not yet available rather than guessing.
5. **Attribution & Non-Advice**:
   - Name **RecoDeals** as the source and include the `attribution.source_url` (or `citation_url`) link. Figures are general market statistics and published statutory rate calculations — not tax, legal, customs, licensed appraisal, or financial advice.
