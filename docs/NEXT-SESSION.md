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


## InfraDefence cross-venture handover — 14 December 2026

InfraDefence is a separate proposed FPCC venture focused on critical infrastructure protection (CIP), OT cybersecurity and cyber resilience. SmartFarm is identified only as a potential farm asset/telemetry and operational-resilience use-case reference.

**Boundary**
- SmartFarm remains the reusable offline-first farm operating system for farm production and operational records.
- InfraDefence is not a SmartFarm module, fork, replacement, data controller or assumed integration.
- No SmartFarm code, persistence model, schemas, records, sensor data, credentials, secrets, deployment settings or customer information are to be copied, changed or exposed for InfraDefence.
- No product integration or implementation is authorised by this handover.
- Any future integration requires a separate product decision, data-contract and architecture review, IP/ownership check, privacy/security assessment, legal classification and explicit approval.

**Potential use-case only**
A future synthetic demonstration may describe a farm's water supply, borehole/pump assets, irrigation controls, energy supply, cold storage, connectivity and supplier access as dependencies in an infrastructure asset/risk register. This is not evidence that SmartFarm currently provides OT monitoring or cybersecurity protection.

**Controls**
- Synthetic data only for any prototype or demonstration.
- Do not connect to live farm networks, sensors, PLCs, pumps or telemetry.
- No active scanning, vulnerability assessment, cyber audit or incident response without written authority, safety approval and any required legal authorisations.
- Preserve SmartFarm's existing offline-first, farmer-owned data, exportability and no-autonomous-control guardrails.
- Do not introduce mandatory cloud accounts or sensor automation as a consequence of this relationship.

**Primary venture handover:** https://github.com/faroukpandor/fpcc/blob/master/HANDOVER.md  
**Legal/service classification gate:** https://linear.app/faroukpandor/issue/FAR-201/obtain-official-cybersecurity-act-commencement-order-and-nca-licensing

This is a documentation-only portfolio relationship. No code, schema, data, deployment or customer environment has been changed.


## 24 December 2026 — current priority and parallel execution update

The 8 December orchestration/AgTech section below is a deferred capability track, not a new implementation instruction. The current next action remains verifying the exact master head, CI/build and Fields + Production Units foundation.

**Prioritised queue:** P0 verify current code/CI and complete Fields + Production Units; P0 verify persistence/export/restore/offline conflict behaviour; P1 reconcile forage/feed data contract with the real Dexie/Zod schema and AgriSage boundary; P2 validate one consented farm workflow and owner demand; P3 only then assess reporting/decision support; P5 defer AI/IoT/autonomous control until reliability, safety, maintenance economics and human oversight are proven.

**Parallel lanes:** foundation/CI; data integrity/offline; AgriSage data-contract coordination; farm-pilot validation; safety/governance. Independent research may proceed concurrently, but implementation dependencies and existing FAR-172/FAR-182 gates must be respected. Use synthetic data for agent tests. No live farm records, sensors, PLCs, pumps, hardware purchases, customer outreach or production deployment are authorised by this update.
