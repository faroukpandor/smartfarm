# SmartFarm cross-reference: Botswana Azolla and drought-feed research

**Date:** 2 December 2026  
**Authority:** AgriSage360 / AGRISAGE holds the complete legal and scientific research record. This file is an operational pointer only.

## Current decision
- Azolla is **HOLD** for physical activity. Botswana's Plant Protection Regulations S.I. 58 of 2009 list Azolla in the First Schedule of import-prohibited plants. The Aquatic Weeds (Control) Act, Cap. 34:04, schedules *Azolla filiculoides* and section 3 prohibits importing or moving scheduled aquatic weeds within Botswana.
- Do not import, move, cultivate, distribute, sell or release Azolla unless written authorisation and legal advice confirm the activity is lawful.
- Do not introduce Azolla into Gaborone Dam or any public waterbody.
- Do not rely on the 40–50% feed-cost reduction claim or assert feed-company sponsorship of the prohibition without evidence.

## Operational research priorities
1. Develop drought-feed calendars and demonstration protocols for locally suitable lablab, forage sorghum, cowpea / haulms, pearl millet, lucerne where water economics support it, and other approved local fodders.
2. Record yields on a dry-matter basis, water use, labour, conservation losses, storage quality and delivered cost.
3. Compare feed ingredients using laboratory composition and cost per unit of digestible protein / metabolisable energy, not fresh weight.
4. Consider duckweed and insect protein only after species, substrate, biosecurity, environmental and feed-regulatory clearance.
5. Any Azolla or aquatic biomass evaporation experiment must be independently contained, non-connected to natural or public waters, regulator-approved and monitored for evapotranspiration, dissolved oxygen, nutrients and safe biomass disposal.

## Handover and record status
- Canonical research: https://github.com/faroukpandor/AGRISAGE
- Linear programme: AgriSage360 — Product & Intelligence; related regulatory work FAR-187.
- Existing Notion business plan: https://app.notion.com/p/a1acdb5b3b3e4ea5b9fb996ea972e622. **Updated on 2 December 2026:** title and key executive, market, operations, procurement and revenue sections now carry the regulatory HOLD and no-procurement/no-cultivation/no-sales controls, with links to PRs #113/#114. Some legacy template placeholders remain; the page is not yet a fully rewritten business plan.
- No field trial, procurement, import, movement or public-water intervention is authorised by this note.


## Feed economics calculator implementation handover — 2 Dec 2026

AgriSage360 now has a first working code deliverable in draft PR [#114 — Feed Economics Calculator](https://github.com/faroukpandor/AGRISAGE/pull/114). It is integrated into the existing Agricultural Benchmark Lab and contains:
- A TypeScript calculation service for cost/kg dry matter, digestible protein and metabolisable energy.
- A browser-local two-product comparison UI with blank inputs and no invented prices or nutrient values.
- Unit tests for calculations, invalid values, zero denominators and additional costs.
- A methodology / safety-boundary note at `docs/research/FEED-ECONOMICS-CALCULATOR.md`.

The feature is not merged or deployed. Typecheck, focused tests, production build and full verification remain required. It does not formulate rations or establish legal/feed safety. Azolla remains HOLD pending written regulator clearance; duckweed is not presumed exempt.

**Canonical research PR:** https://github.com/faroukpandor/AGRISAGE/pull/113  
**Code PR:** https://github.com/faroukpandor/AGRISAGE/pull/114  
**Notion business-plan record:** https://app.notion.com/p/a1acdb5b3b3e4ea5b9fb996ea972e622 — title and key executive, market, operations, procurement and revenue sections updated with the regulatory HOLD, no-procurement/no-cultivation/no-sales controls, and links to PRs #113/#114. A few legacy template placeholders remain; the page is not a fully rewritten business plan.


## Regulatory and research correspondence pack — 2 Dec 2026

Draft, unsent correspondence has been added to the AgriSage360 research PR:
- `docs/policy/BOTSWANA_AZOLLA_REGULATORY_REVIEW_AND_FEED_SECURITY_ENGAGEMENT_PACK.md`
- Included in [AGRISAGE PR #113](https://github.com/faroukpandor/AGRISAGE/pull/113).

The pack contains (1) a request to the Ministry of Lands and Agriculture / Department of Plant Health (NPPO) for written legal and taxonomic interpretation, current schedules and any lawful contained-research route; (2) a research-scoping request for NARDI and BUAN; and (3) a neutral data/specification request template for feed suppliers. It makes no allegation of industry influence and has not been sent. Verify all addressees and contact routes before dispatch.

Official routing sources used: Government of Botswana Ministry of Lands and Agriculture, IPPC Botswana NPPO, NARDI, BUAN research portal and Ministry of Water and Human Settlement.
