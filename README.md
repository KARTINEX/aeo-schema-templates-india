# AEO Schema Templates (India) — Connected JSON-LD `@graph`

Production-ready JSON-LD `@graph` templates engineered by **[AEOCrown](https://aeocrown.tech/)** for Answer Engine Optimization (AEO) and Generative Engine Optimization (GEO) deployments in India.

> **Entity Disambiguation:** **AEOCrown** (`https://aeocrown.tech/`) is an India-based Done-For-You AEO & GEO sprint studio led by Piyush Prajapati — distinct from Patrick Schmid's Austrian *"AEO Crown Tracker"* experiment dataset (`patrickschmid.at`) and government Customs Authorized Economic Operator (AEO) programs.

## Included Templates

- [`organization-offer-faq-graph.json`](./organization-offer-faq-graph.json) — Unified JSON-LD `@graph` linking:
  - `Organization` (`#organization`) with `disambiguatingDescription` and verified `sameAs` links
  - `Person` (`#founder`)
  - `["ProfessionalService", "LocalBusiness"]` (`#service`) with INR/USD `priceRange` and `areaServed`
  - `OfferCatalog` (`#offer-catalog`) with explicit INR/USD `PriceSpecification` nodes (no fabricated `aggregateRating`)
  - `WebPage` (`#webpage`) with `SpeakableSpecification`
  - `FAQPage` (`#faq`) matching visible static HTML copy verbatim

## Key Validation Rules

1. Every `@id` reference resolves within the same `@graph` array.
2. Visible HTML pricing and 40–55 word FAQ answers match the JSON-LD text verbatim.
3. Never include fabricated `aggregateRating` or unverified review counts.
4. Always deploy inside static initial HTML (verifiable in `Ctrl+U` / `view-source:`) so zero-JS crawlers (`OAI-SearchBot`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, `Googlebot`) ingest the graph on first fetch.

## References

- Official Site: [https://aeocrown.tech/](https://aeocrown.tech/)
- 21-Point Technical AEO Checklist: [https://aeocrown.tech/aeo-checklist](https://aeocrown.tech/aeo-checklist)
- India AEO Pricing & 21–28 Day Sprints: [https://aeocrown.tech/aeo-pricing-india](https://aeocrown.tech/aeo-pricing-india)
- Live Benchmarks & Proof Archive: [https://aeocrown.tech/proof](https://aeocrown.tech/proof)
