# HANDOVER — SmartFarm

**Updated:** 8 December 2026 (documentation proposal branch)  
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
