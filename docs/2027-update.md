# 2027 update: the 6R model, revisited for AI readiness

The phases in this playbook (discovery, disposition, landing zone, waves, cutover) still hold. What changed by 2027 is what a disposition decision has to account for: an application's data readiness for AI now decides its migration path as often as its architecture does. This update revises `docs/SIX_R.md` in place conceptually; apply the additions below alongside the original table.

## 1. Data readiness is a migration gate, not a follow-up project

Add a data readiness check to the assessment template (`templates/app-assessment.md`) and gate wave entry on it:

- **Where does this application's data live, and in what shape?** Structured tables, documents, file shares, event streams. RAG and analytics consume documents and events; training consumes curated, labeled sets. The shape decides the work.
- **Who owns data quality?** An application whose data has no named owner does not get an AI disposition; it gets rehosted and flagged.
- **What is the data class?** PII, regulated, public. Data class decides which model services and regions the data may touch, and it is recorded per application in discovery (`docs/DISCOVERY.md` already captures data class; in 2027 it becomes a gate, not a field).
- Applications that fail the gate are not blocked from migrating; they are blocked from **AI-dependent dispositions** (replatform for RAG, refactor) until the data work is scheduled.

## 2. The 6R table, with 2027 notes

| R | 2027 note |
|---|---------|
| Rehost | Still the default for the long tail. Add one step: land data in S3-friendly shapes during the move so a later replatform does not need a second data migration. |
| Replatform | Now includes **data replatforming**: databases to managed services with CDC into a lakehouse, file shares to S3 with metadata, event producers to managed streaming. This is the R that unlocks RAG and feature stores. |
| Repurchase | SaaS evaluation now includes the vendor's AI data terms: what they train on, retention, and regional processing. Add these to the repurchase checklist. |
| Refactor | Reserved for applications where AI is the business case (search, support, document processing). A refactor without a data pipeline design is a rewrite, not a refactor. |
| Retire | Unchanged, and still underused. AI discovery tooling makes retire candidates easier to prove: zero real usage in flow data over 90 days. |
| Retain | Now an explicit, priced position with a revisit date, especially where data cannot move yet (gravity, regulation, egress cost). |

## 3. Replatforming data for RAG and feature stores

- **Documents for RAG**: land source documents in S3 with stable keys and metadata (owner, data class, source system, updated timestamp). Embeddings and vector indexes are derived data: store them in a managed vector store, version them by embedding model, and plan to rebuild them rather than migrate them.
- **Features for ML**: identify the three to five data sources per AI use case and give them a CDC path (DMS, Debezium, or native replication) into the lakehouse during the migration waves, not after. Feature freshness requirements decide the mechanism; batch is fine until a use case proves it needs streaming.
- **Do not build the AI platform during the migration waves.** Build the data paths. Platforms built mid-migration serve the migration team's guesses, not the product teams.

## 4. GPU landing zone readiness

Add to the readiness list in `docs/LANDING_ZONE.md`:

- GPU quota requested and approved in the target regions (P and G families; capacity reservations for planned training). This is a Wave 0 deliverable with lead time in weeks.
- A dedicated AI account with its own SCPs, budget, and alarms, separate from general workload accounts.
- Private endpoints for managed model services; model-call logging (model, tokens, caller) into the central log archive.
- Tagging extended with `DataClass` and `AIWorkload` so cost and audit can follow AI usage from the first workload.

## 5. The migration factory, with AI-assisted discovery

The wave model in `docs/WAVES.md` becomes a factory when discovery is continuous:

- **Continuous discovery**: agentless discovery and flow analysis run for the whole program, refreshed monthly. Wave planning consumes a current inventory, not the snapshot from program start.
- **AI assistance where it is strong**: extracting dates and clauses from contracts and license documents, drafting dependency narratives for owner review, clustering applications into wave candidates by utilization and dependency shape.
- **Humans keep the gates**: disposition per application, wave entry, and cutover approval stay human decisions recorded in the assessment template. The factory's speed comes from better inputs, not from removing approvals.
- Measure the factory: applications assessed per week, test-migration pass rate, and percent of waves that cut over without rollback. If the pass rate drops, the factory slows down and fixes inputs; it does not push harder.
