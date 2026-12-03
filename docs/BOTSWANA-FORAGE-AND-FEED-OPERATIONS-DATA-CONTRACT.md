# Botswana Forage and Feed Operations — SmartFarm Data Contract

**System owner:** SmartFarm — farm operational system of record  
**Intelligence owner:** AgriSage360 — forage/feed research, advisory logic and market intelligence  
**Field-service partner:** AgriSolutions — consented inspections and implementation  
**Status:** Documentation proposal only; no schema or application code changed  
**Date:** 3 December 2026

## 1. Purpose

Define how SmartFarm could record forage production, conserved fodder and feed use without turning the farm-management application into a procurement marketplace or veterinary/nutrition decision engine.

This extends the existing SmartFarm concepts of CropCycle, LivestockGroup, InputItem, InventoryTransaction, Task, IrrigationEvent, Observation, Expense, Sale, Supplier, Attachment, SourceRecord and AdvisoryNote. Any future implementation must preserve offline-first operation, data ownership, exportability and source provenance.

## 2. Ownership and boundaries

- **SmartFarm:** operational records for each farm's fields, forage crops, harvested/conserved batches, feed stores, movements, feeding events, losses and costs.
- **AgriSage360:** canonical species/variety knowledge, forage suitability evidence, feed-quality interpretation, dry-matter economics, buyer/supplier intelligence and advisory workflows.
- **AgriSolutions:** consented field data capture, farmer training, sampling/inspection coordination and service delivery under written scope.
- **Animal nutrition/veterinary professional:** approves ration formulation, feed-risk interpretation and species/production-class recommendations.

Do not duplicate the AgriSage360 supplier directory or buyer procurement records in SmartFarm. SmartFarm may hold a farm's own supplier reference and purchase/receipt records needed for inventory accounting, with restricted personal data.

## 3. Proposed record concepts (not implemented)

### ForageCropCycle
- id, farmId, fieldId, species, variety/cultivar, seedLotReference
- plantingDate, area, areaUnit, establishmentMethod
- irrigation/water source reference, input records, labour and cost references
- observation dates, harvest dates, status
- source/provenance references and confidence/verification label

### FodderBatch
- id, farmId, sourceCropCycleId (optional), productType
- species/crop description, batch/harvest/cut date
- conservation method (hay, silage, other), storage location reference
- bale/form, count, measured/declared average weight, total as-fed quantity and unit
- dryMatterFraction, sampling date/method, moisture and laboratory result references
- visible condition/contamination observations, inspector and inspection date
- batch status (planned, harvested, curing/ensiling, stored, opened, consumed, quarantined, disposed)
- source/evidence label, attachments and notes

### FeedInventoryMovement
- id, farmId, fodderBatchId or inputItemId
- movement type (receipt, transfer, feeding issue, spoilage, adjustment, disposal)
- quantity, unit, date, source/destination store, related task/expense/order reference
- recordedBy, evidence reference, offline-created timestamp and sync status

### FeedingEvent
- id, farmId, livestockGroupId (or approved animal reference)
- date/time, feed batch references, quantity as-fed, unit
- dry matter fraction and calculated dry matter quantity only when supported by measured/declared data
- purpose/production stage, responsible person, observation and source reference
- optional link to a separately approved ration plan; never generate a ration from this record alone

## 4. Measurement and data-quality rules

- Preserve the original unit and value; store normalized units only alongside the source value.
- Clearly distinguish fresh/as-fed mass from dry matter.
- A dry-matter fraction is a decimal from 0 to 1, with sample date, method and evidence source. Missing data stays null; never default to an assumed value.
- Distinguish measured, supplier-declared, farmer-estimated and modelled quantities.
- Retain batch identity through harvest, storage, transfer, feeding and disposal.
- Do not infer crude protein, energy, digestibility, safety or feed grade from product name, crop species or image.
- Laboratory results must retain laboratory identity, method, date, units, sample reference and certificate attachment.
- Record contamination, mould, heating, spoilage and quarantine observations without claiming that a visual record certifies safety.
- All recommendations must link to versioned AgriSage360 source records and display uncertainty and jurisdiction.

## 5. Offline-first and privacy requirements

All new records must be creatable offline, have stable local IDs, record creation/update times and sync idempotently. Conflict handling must not silently overwrite measured weights, test results or batch traceability. Export must preserve units, evidence labels, source references and batch relationships.

Exact farm coordinates, farmer identity/contact details, supplier contacts and commercial quotations remain private farm data. Apply role-based access and consent; public demo fixtures must be synthetic. Do not store personal data in source-controlled seed files.

## 6. Analytics candidates (later, gated)

After the basic records are reliable:
- forage area, establishment and harvest records by season
- as-fed tonnes and dry-matter tonnes by batch
- dry-matter losses between harvest, storage and issue where measured
- feed cost per as-fed and dry-matter tonne
- farm-produced versus purchased feed share
- inventory days/stockout and spoilage indicators
- water and labour cost per forage area/unit of dry matter where data quality permits
- feed cost per livestock group/production period, with nutritionist-approved interpretation

Do not compare farms or publish benchmarks without comparable definitions, consent, adequate sample sizes and privacy controls. Do not turn these metrics into unqualified yield, profitability or animal-performance promises.

## 7. Non-goals

- Supplier marketplace, public stock listings or live prices.
- Automated ration formulation or veterinary diagnosis.
- Automated declaration that a feed batch is safe.
- Legal movement/permit approval.
- Credit scoring, lending or stock financing.
- Sensor or AI integration before core offline records and data quality are proven.

## 8. Implementation gate

No code or schema migration is authorised by this document. Before implementation, reconcile with docs/DATA-MODEL.md, docs/PRODUCT-SPEC.md, docs/ARCHITECTURE.md and the current roadmap. Build only the minimum fields required by a real farm workflow, add migration/export tests, validate offline sync and obtain qualified review of nutrition-related terminology.

Canonical procurement specification: https://github.com/faroukpandor/AGRISAGE/blob/main/docs/BOTSWANA-FODDER-MARKET-VALIDATION-AND-PROCUREMENT-PILOT.md

**Current decision:** documentation accepted for review; implementation remains gated on verified farm demand, a tested workflow and evidence that the new fields materially improve farm operations.
