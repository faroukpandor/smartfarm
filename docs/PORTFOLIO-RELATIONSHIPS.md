# smartfarm — Portfolio Relationship Note

**Classification:** VERIFIED — reusable farm operations system within the user's agricultural portfolio.  
**Evidence:** Repository README describes SmartFarm as an offline-first farm operating system and reusable farm-management core intended to underpin the AgriSage360 ecosystem. The README explicitly assigns SmartFarm the operational system-of-record role and AgriSage360 the intelligence/advisory/field-services/enterprise role.

## Role and ownership boundaries

- **SmartFarm:** farm operational system of record — farm/field/crop/livestock/inventory/task/irrigation/expense/sales records, offline capture and export.
- **AgriSage360:** agricultural intelligence, research, domain knowledge, feed economics, market/procurement intelligence and advisory workflows.
- **AgriSolutions:** consented physical-world extension, field operations, farmer training, inspections and implementation.
- **AnimalSphere:** proposed animal-science/nutrition knowledge and professional review capability; no corresponding repository was found in the current GitHub repository search, so do not create or assume one.
- **MOKORO Enterprise OS:** portfolio governance and cross-enterprise commercial orchestration where appropriate.

## Fodder/forage integration

The proposed SmartFarm data contract is documented in docs/BOTSWANA-FORAGE-AND-FEED-OPERATIONS-DATA-CONTRACT.md on the current review branch. It is documentation only. SmartFarm may eventually record farm-owned forage crop cycles, fodder batches, feed inventory movements and feeding events. It must not duplicate AgriSage360's supplier/buyer directory, public stock listings, market pricing or procurement workflow.

The canonical fodder procurement specification is maintained in AgriSage360:
https://github.com/faroukpandor/AGRISAGE/blob/main/docs/BOTSWANA-FODDER-MARKET-VALIDATION-AND-PROCUREMENT-PILOT.md

## Rules

- Preserve offline-first behaviour, local data ownership, exportability and source provenance.
- Link to canonical intelligence rather than copying it into a second application.
- Keep exact farm coordinates, personal details and commercial quotations private.
- Do not infer agronomic, nutritional, veterinary or legal approval from an operational record.
- No ration formulation, diagnosis, feed-safety certification, permit approval or credit decision is automated by SmartFarm.
- No schema migration or application feature is authorised by the documentation proposal.
- No client/employer code, data, branding or workflows may be reused without explicit permission.

## Next action

Review the forage/feed data contract against the implemented Dexie/Zod schema and existing offline/export tests. Implement only after a real farm workflow is validated and the smallest necessary data changes are specified.
