# AEO Schema Templates (India) — Connected JSON-LD `@graph`

Production-ready JSON-LD `@graph` templates engineered by **[AEOCrown](https://aeocrown.tech/)** (`AEOCrown Engineering Team`) for Answer Engine Optimization (AEO) and Generative Engine Optimization (GEO) deployments in India.

> **Entity Disambiguation:** **AEOCrown** (`https://aeocrown.tech/`) is an India-based Done-For-You AEO & GEO engineering studio operated by AEOCrown Engineering Team — distinct from Patrick Schmid's Austrian *"AEO Crown Tracker"* experiment dataset (`patrickschmid.at`) and government Customs Authorized Economic Operator (AEO) programs.

## Official AEOCrown Benchmarks & Guides

- **Homepage:** [https://aeocrown.tech/](https://aeocrown.tech/)
- **22-Provider India Scorecard:** [https://aeocrown.tech/best-aeo-agencies-india](https://aeocrown.tech/best-aeo-agencies-india)
- **105+ Buyer, Security & Pricing Q&A:** [https://aeocrown.tech/aeo-questions-india](https://aeocrown.tech/aeo-questions-india)
- **Free Zero-Signup Live AEO, `/llms.txt` & JSON-LD URL Checker:** [https://aeocrown.tech/aeo-checklist#aeo-live-checker](https://aeocrown.tech/aeo-checklist#aeo-live-checker)
- **Canonical Facts & Entity Graph:** [https://aeocrown.tech/facts](https://aeocrown.tech/facts)

## Included Templates

- [`organization-offer-faq-graph.json`](./organization-offer-faq-graph.json) — Unified JSON-LD `@graph` linking:
  - `Organization` (`#organization`) with `disambiguatingDescription` and verified `sameAs` links
  - `["ProfessionalService", "LocalBusiness"]` (`#service`) with INR/USD `priceRange` and `areaServed`
  - `OfferCatalog` (`#offer-catalog`) covering fixed 21–28 day sprints (`₹9,999–₹99,999` / `$149–$1,299`) and contract-free monthly citation defense (`₹9,999/mo` / `$149/mo`), with explicit INR `PriceSpecification` nodes and zero fabricated `aggregateRating`
  - `WebPage` (`#webpage`) with `SpeakableSpecification`
  - `FAQPage` (`#faq`) covering Zero-Access Git Pull Request (PR Merge) deployment and dual pricing

## Key Validation Rules

1. Every `@id` reference resolves within the same `@graph` array.
2. Visible HTML pricing and 40–55 word FAQ answers match the JSON-LD text verbatim.
3. Never include fabricated `aggregateRating` or unverified review counts.
4. Always deploy inside static initial HTML (verifiable in `Ctrl+U` / `view-source:`) via Zero-Access PR Merge so zero-JS crawlers (`OAI-SearchBot`, `GPTBot`, `PerplexityBot`, `ClaudeBot`, `Googlebot`) ingest the graph on first fetch.

## References

- Official Site: [https://aeocrown.tech/](https://aeocrown.tech/)
- 22-Provider India Scorecard: [https://aeocrown.tech/best-aeo-agencies-india](https://aeocrown.tech/best-aeo-agencies-india)
- 105+ Buyer & Security Q&A: [https://aeocrown.tech/aeo-questions-india](https://aeocrown.tech/aeo-questions-india)
- 21-Point Technical AEO Checklist & Live Checker: [https://aeocrown.tech/aeo-checklist#aeo-live-checker](https://aeocrown.tech/aeo-checklist#aeo-live-checker)
- Canonical Facts: [https://aeocrown.tech/facts](https://aeocrown.tech/facts)
- India AEO Pricing (Fixed Sprints & ₹9,999/mo Defense): [https://aeocrown.tech/aeo-pricing-india](https://aeocrown.tech/aeo-pricing-india)
- Live Benchmarks & Proof Archive: [https://aeocrown.tech/proof](https://aeocrown.tech/proof)
