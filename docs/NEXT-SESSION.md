# Next Session

**Repository:** `faroukpandor/smartfarm`

## Single recommended starting point
Verify the GitHub Actions build, then implement **Fields + production units** on top of the existing farm persistence layer.

## Required sequence
1. Reconcile `README.md` with what is actually implemented.
2. Confirm the CI install/build result.
3. Add Field/ProductionUnit Zod models and Dexie tables.
4. Extend the Farm Setup workflow to create and edit fields.
5. Load persisted field records into the dashboard.
6. Add export tests for the growing local data contract.
7. Update `docs/ROADMAP.md`, `docs/STATUS.md`, and this file.

## Architectural guardrail
Do not introduce AI, sensor automation, lending decisions, autonomous irrigation or mandatory cloud accounts before basic records are reliable, exportable and offline usable.


## Fodder/forage operations handover — 3 December 2026

A documentation-only data contract is under review on branch docs/botswana-forage-feed-data-contract: docs/BOTSWANA-FORAGE-AND-FEED-OPERATIONS-DATA-CONTRACT.md. It proposes future farm-level records for forage crop cycles, conserved fodder batches, feed inventory movements and feeding events. No application code, schema, migration or workflow has been changed.

The boundary is deliberate: SmartFarm records farm-owned operational facts offline-first; AgriSage360 owns forage/feed intelligence, research, procurement and advisory models; AgriSolutions performs consented field services. Do not build a marketplace or duplicate the supplier/buyer intelligence register in SmartFarm. Do not generate rations, diagnose disease or certify feed safety.

**Next implementation remains gated:** verify the existing Fields + Production Units foundation and CI/build first; then reconcile the proposed fodder records with the actual Dexie/Zod schema, export contract and offline conflict behaviour. Add only the smallest fields needed by a real farm workflow, after a validated pilot. Keep exact locations and personal/commercial data private.

Canonical procurement specification: https://github.com/faroukpandor/AGRISAGE/blob/main/docs/BOTSWANA-FODDER-MARKET-VALIDATION-AND-PROCUREMENT-PILOT.md
