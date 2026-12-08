# BioBoundary Predator-Risk Monitoring — Optional SmartFarm Integration

**Status:** Proposed data-model extension only. No integration, pilot, device deployment or live data sync is implemented.  
**Canonical strategy record:** [AgriSage360 BioBoundary funding, partnership and commercialisation opportunity](https://github.com/faroukpandor/AGRISAGE/blob/main/docs/opportunities/bioboundary-funding-and-commercialisation-initiative.md)

## Product rationale

SmartFarm is the operational farm-management system of record. If Wild Entrust and participating farmers later approve a field pilot, SmartFarm could support offline-first recording of livestock exposure, predation incidents, intervention dates, device maintenance and observed outcomes. This is a possible monitoring aid—not a substitute for the research team's study database, scientific protocol or data governance.

BioBoundary is external research led by Dr Peter Apps within Wild Entrust Africa's Botswana Predator Conservation programme. SmartFarm does not own or control the technology, chemical formulation, trial data or research IP.

## Proposed record types (not yet implemented)

### 1. PredatorIncident
- id
- farmId (internal opaque identifier)
- observedAt
- livestockSpecies
- livestockCountAffected
- ageClass
- incidentType (attack, injury, loss, near-miss, uncertain)
- suspectedPredator (nullable)
- predatorAttributionConfidence (low, medium, high, unconfirmed)
- evidenceNotes
- observerRole
- sourceRecordId (optional external research reference)

### 2. ProtectionIntervention
- id
- farmId
- interventionType (herding, enclosure, fencing, deterrent collar, other)
- interventionDescription
- startDate
- endDate
- protocolReference
- authorisedBy
- consentReference
- deviceOrCollarId (optional)
- refillOrMaintenanceDate (optional)
- notes

Do not store active chemical recipes, concentrations, preparation instructions or hazardous handling information.

### 3. OutcomeObservation
- id
- farmId
- observationPeriodStart
- observationPeriodEnd
- livestockSpecies
- livestockAtRisk
- incidentsObserved
- lossesObserved
- survivalObserved
- otherConcurrentInterventions
- adverseEvents
- observer
- reviewStatus (unreviewed, reviewed, excluded)
- limitations

### 4. PilotGovernance
- pilotId
- protocolVersion
- participantConsentStatus
- dataController
- permittedUses
- retentionRule
- accessRule
- withdrawalStatus
- dataExportApproval

## Data-quality and research safeguards

- Preserve the observation unit and denominator. A count of incidents is not the same as an attack rate.
- Record baseline and follow-up periods explicitly.
- Do not infer causality from before/after records without an appropriate design.
- Record other simultaneous changes (herding, kraal, fencing, season, predator activity, livestock numbers).
- Keep missing, uncertain and unverified values explicit; never silently convert them to zero.
- Separate farmer-reported outcomes from verified observations.
- Do not aggregate or publish small-sample farm data that could identify owners or sites.
- Offline-first operation must include encrypted device storage, role-based access and controlled export before any real pilot.
- Use synthetic test data during development.

## Implementation gate

No schema, UI, sync, dashboard or integration work should begin until:
1. Dr Apps / Wild Entrust confirms interest and permitted purpose in writing.
2. A field protocol and data dictionary are supplied or approved.
3. Participant consent, research ethics, data ownership, controller roles, retention and publication rights are documented.
4. The proposed data fields are reviewed by the project research team.
5. A separate implementation issue and test plan are approved.

## Initial task

Keep this as a documented future integration opportunity. The immediate project work belongs in AgriSage360: confirm the funding need, gather approved evidence, prepare the draft brief and map appropriate funders. Do not build a SmartFarm feature ahead of that approval.

## Sources

- Wild Entrust BioBoundary: https://www.wildentrust.org/projects/bioboundary%3A--creating-safe-spaces-for-humans-and-wildlife
- Wild Entrust project reports: https://www.wildentrust.org/post/goats-do-roam-a-new-bioboundary-experiment-makes-it-safe-for-them-to-do-so
