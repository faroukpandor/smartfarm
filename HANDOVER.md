# HANDOVER — SmartFarm

**Updated:** 24 December 2026  
**Repository:** faroukpandor/smartfarm  
**Default branch:** master (re-check current remote before work)  
**Portfolio role:** farm-owned operational records and offline-first farm workflows.  
**Status:** prototype/experimental; current build, CI, production and customer-pilot status must be re-verified before implementation. Do not infer production readiness from repository presence.

## Identity and boundaries

SmartFarm is the operational farm record layer. It should record farm-owned facts such as fields, production units, livestock/production events, forage batches, inventory movements and feeding events. AgriSage360 owns agricultural research, decision-support intelligence, procurement and advisory models. AgriSolutions provides consented field services. FPCC coordinates portfolio tasks and evidence; it is not the farm database. Keep the existing AgriSphere legacy/reference boundary; do not copy its source into SmartFarm.

## Read-first documents

1. README.md and this HANDOVER.md.
2. docs/NEXT-SESSION.md — current next implementation gate.
3. docs/ARCHITECTURE.md, docs/DATA-MODEL.md and docs/PRODUCT-SPEC.md.
4. docs/BOTSWANA-FORAGE-AND-FEED-OPERATIONS-DATA-CONTRACT.md.
5. docs/PORTFOLIO-RELATIONSHIPS.md and docs/ROADMAP.md if present; verify paths before relying on them.
6. docs/AI-AGENT-STRATEGIC-RECOMMENDATIONS.md — strategic candidates only, not permission to implement.

## Current verified context and limitations

- Existing handover directs the next session to verify GitHub Actions/build and implement Fields + Production Units on the existing farm persistence layer.
- The required sequence includes reconciling README with implementation, checking CI, adding/validating Field and ProductionUnit models/tables, extending Farm Setup, loading persisted records and testing export.
- The forage/feed data contract is a documentation proposal. It is not an implemented schema, migration or workflow.
- No current CI/build result, production deployment, paid farmer/customer, validated field pilot or live sensor integration is asserted by this handover. Re-check current evidence before any claim.

## Priority order

1. Verify exact default-branch SHA, current workflow results and actual persistence/export implementation.
2. Complete the Fields + Production Units foundation and tests as specified in docs/NEXT-SESSION.md.
3. Reconcile forage/feed records with the actual Dexie/Zod model, export contract and offline conflict behaviour.
4. Validate one real farm workflow and obtain permission before using farm/customer data.
5. Only after reliable, exportable, offline records exist, consider additional decision support or integrations.

## AI, sensors and automation guardrails

Do not introduce AI, sensor automation, lending decisions, autonomous irrigation, disease diagnosis, ration formulation or mandatory cloud accounts before the basic records are reliable, exportable and offline usable. Use manual-first capture and deterministic calculations first. Any later AI or sensor pilot requires a documented farm need, data quality assessment, maintenance and total-cost analysis, privacy/security review, safe failure mode, human oversight and explicit owner approval. Never represent an advisory output as veterinary, agronomic or regulatory certification.

For orchestration, use FPCC's lead-coordinator model only as an external work-management method. SmartFarm specialists must work within this repository's data boundary. Use synthetic data for agent tests, one active writer per schema/path, independent QA and evidence-backed handovers. No agent may autonomously change live farm records or control equipment.

## Verification and release

Re-run the repository's actual CI/build/test commands from package.json and current workflow files; record exact commands, commit, environment, outcomes and skipped checks. Inspect export/backup/restore, offline behaviour, schema migration and data-loss risks. Preview is not production verification. Do not deploy, contact farms, purchase hardware, activate sensors or change external systems without explicit approval.

## Next action

Verify the existing Fields + Production Units foundation and CI/build first. Do not begin AI or IoT implementation. Update this handover and docs/NEXT-SESSION.md with exact evidence after verification.



## 8 December 2026 — PR #10 exact-head review

Read-only review confirms PR #10 adds this root handover and updates the two existing planning documents only. Head: `016e888576f882df2c6a3e2b7bf7044f036b9a50`; PR remains open/draft/unmerged. Exact-head CI run 47997105901 completed successfully. No local tests or build commands were run in this review. This does not verify the app's production status or complete the Fields + Production Units foundation; that remains the immediate implementation priority. AI/IoT remains deferred.


## 24 December 2026 — equality-led efficiency and parallel task routing

The portfolio doctrine is **Towards Equality, Led by Efficiency**. SmartFarm should support practical access for small and remote producers through reliable, affordable, offline-first, exportable and locally maintainable workflows. Do not add costly always-on dependencies or advanced features that undermine farmer access.

### Current task priorities

- **P0.1:** Re-check the exact master SHA, CI/build and current app implementation; distinguish source code from deployed status.
- **P0.2:** Complete and test the Fields + Production Units foundation on the existing persistence layer.
- **P0.3:** Verify data persistence, export/restore, offline behaviour and conflict handling before extending the schema.
- **P1:** Reconcile the forage/feed data contract with the actual Dexie/Zod schema and AgriSage's research/advisory boundary.
- **P2:** Validate one real farm workflow, obtain farm-owner permission and define the minimum data fields, user value and affordability.
- **P3:** Consider reporting or decision-support features only after reliable records, export and offline use are proven.
- **P5 / deferred:** AI/IoT, autonomous irrigation, disease diagnosis, ration formulation, lending decisions and mandatory cloud accounts remain deferred until a validated need, data quality, safety, maintenance economics and human oversight are established.

### Parallel work lanes

1. **Foundation and CI:** exact-head verification, Fields/Production Units, tests and build.
2. **Data integrity:** export/restore, offline conflict behaviour and schema migration.
3. **AgriSage coordination:** forage/feed data contract and research/advisory boundary; do not duplicate the AgriSage engine.
4. **Pilot validation:** one consented farm workflow, baseline, acceptance criteria and maintenance/affordability assessment.
5. **Safety and governance:** synthetic data for agent tests, least privilege, no live equipment control and explicit owner approval.

Independent research and documentation can proceed in parallel. Implementation remains dependency-gated. No live farm data, sensor connection, hardware purchase, customer contact, production deployment or equipment control is authorised by this handover.
