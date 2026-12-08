# AI Agent Strategic Recommendations

This repository may serve as an experimental/legacy farm-management asset. **Do not automatically merge it into AgriSage360.**

Evaluate the existing functionality against AgriSage360 before reusing code. Useful external candidates include Project NOMAD for offline-first knowledge architecture, WeKnora for knowledge/RAG, Supervision for computer vision and Supabase for data synchronisation.

The agent should first identify reusable domain logic, data models and field workflows. Prefer migration or extraction over duplicated parallel products when there is genuine overlap. Preserve provenance and avoid introducing dependencies solely because they are trending.

## Orchestration and automation — deferred, not a build instruction (8 December 2026)

The 10-80-10 brief/execute/verify pattern can be used to coordinate research and development work, but SmartFarm should not acquire an autonomous agent runtime. FPCC coordinates the work; SmartFarm remains the source of farm operational facts. A specialist agent may propose a schema or analysis, but a human must approve migrations, live data changes and any action affecting farm equipment or production decisions.

**Build order is binding:** reliable fields and production units → validated farm records → export/restore and offline conflict behaviour → one consented farm pilot → only then evaluate AI/IoT decision support. No AI, sensors, autonomous irrigation, disease diagnosis, ration formulation, lending decisions or mandatory cloud accounts before the foundational records are reliable, exportable and offline usable.

Use synthetic data for orchestration tests. Any future AI/IoT proposal must include a real user problem, baseline, data-quality review, failure mode, maintenance and total-cost analysis, privacy/security assessment, human oversight and evidence of farm-owner demand. Compare existing Aether/other agent references before considering any dependency; do not duplicate infrastructure.
