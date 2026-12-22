# Open Data Hub — Business KPI discovery and approval

| Field | Value |
| --- | --- |
| Date | 2026-12-22 |
| Scope | AI Impact Observability |
| Status | Proposed |
| Authors | [Lukasz Cmielowski](https://github.com/LukaszCmielowski) |
| Supersedes | N/A |
| Superseded by | N/A |
| Tickets | None assigned |
| Other docs | [AI Impact Observability](ODH-ADR-0001-ai-impact-observability.md), [Data Connect Hub](../data-connect-hub/ODH-ADR-0001-data-connect-hub.md), [Auto Query Engine](../auto-query-engine/ODH-ADR-0001-auto-query-engine.md) |

## What

We propose a project-scoped **Business KPI Catalog** within AI Impact Observability. Customers can register metrics they already trust or ask the component to suggest candidates from an authorized source. Both paths produce a draft for business-owner approval. Published definitions are reusable across AI applications and dashboards.

## Why

A warehouse may record a promised shipping date, a revised promise and an actual dispatch time. A discovery tool can find the columns and infer a relationship. Only the business owner can confirm which promise determines success and how cancellations count. If each dashboard makes that choice independently, two teams can report different results for the same agent.

## Goals and non-goals

- Minimize setup for customers who already have a KPI or only have an extract.
- Trace every published number to an approved formula, source revision and observation window.
- Keep existing enterprise metric definitions authoritative when supplied. The catalog stores references and approved mappings, without duplicating the organization's data catalog.
- Leave experiment design and impact estimates to [ADR 0001](ODH-ADR-0001-ai-impact-observability.md). Discovery cannot determine causal impact.

## How

### Source options

| Proposed phase | Input | Customer provides | Component returns |
| --- | --- | --- | --- |
| Pilot | Data Connect Hub connection | Authorized tables or views and a date range | Candidate joins, metrics and bounded previews |
| Pilot | Explicit definition or SQL | Existing metric reference, formula or reviewed read-only query | Mapped columns, example values and validation results |
| Pilot | CSV or Excel | A worksheet or file, reporting period, timezone and column mapping | Validated snapshot with a declared unit or aggregate grain |
| Later | Natural language | A question such as “How often do we ship on time?” | Draft definition with unresolved business choices highlighted |
| Later | BI or semantic model | Authorized reference from Superset, Power BI, Tableau or Apache Ossie | Source-linked draft, subject to connector and formula support |
| Later | API or events | Versioned observations, event IDs and occurrence times | Deduplicated updates and delivery status |

These are proposed integration paths. The pilot can use schema metadata and templates without a model. Where available, Auto Query Engine could propose joins or generate candidate SQL. A customer-supplied semantic model, including an export from NVIDIA Auto Ontology, could provide business vocabulary. None of these sources implies approval.

### Publication workflow

```mermaid
flowchart LR
    A[Authorized source] --> B[Discover candidates]
    A --> C[Map an existing KPI]
    B --> D[Draft and preview]
    C --> D
    D --> E{Owner confirms meaning and counts?}
    E -->|Revise| D
    E -->|Approve| F[Publish immutable KPI version]
    F --> G[Bind to AI workflow]
    F --> H[Backfill and refresh observations]
    G --> I[Impact analysis]
    H --> I
    I --> J[Approved Superset dataset]
```

1. **Discover.** Read authorized metadata, infer relationships and profile bounded samples where permitted. Suggest KPIs with supporting fields, inferred joins and unanswered questions. For example, ask whether the original or revised shipping promise applies. Do not ask the user to draw table relationships.
2. **Validate.** Check types, missing timestamps, duplicate business keys and joins that multiply rows. Compare sample numerator and denominator counts with an owner-selected trusted report for the same period. Show differences and block publication on unresolved validation failures.
3. **Approve.** The business owner confirms meaning, exclusions, direction and evidence. Record the approver, time and source revision. Drafts never appear as approved dashboard metrics. A rejected suggestion can be edited or discarded.
4. **Collect.** Backfill the approved time range and refresh incrementally. Use project, KPI version, period, dimensions and source revision to identify aggregate observations. Replace corrected snapshots atomically and retain their provenance. Deduplicate individual outcomes by scoped business key and version.
5. **Monitor.** A changed formula or incompatible schema creates a new draft. Pause affected refreshes, mark the last valid data stale and notify the owner. Keep historical comparisons pinned to one version unless an explicit backfill recomputes both arms. Recheck source permissions at refresh and publication.

### Example catalog entry and workflow binding

This illustrative configuration separates a business definition from one team's pilot settings. The query reference identifies reviewed logic in the customer's environment.

```yaml
metric:
  id: on_time_shipment_rate
  version: 1
  owner: fulfillment
  source:
    connection: warehouse
    queryRef: eligible_orders_v1
  unit: order
  population: Eligible orders whose original shipping deadline has passed
  numerator: Orders shipped by the original deadline
  denominator: All eligible orders including cancellations
  aggregation: ratio_of_sums
  percentageScale: 100
  period: original_deadline_day
  timezone: Europe/Warsaw
  direction: maximize
  refresh: daily
analysis:
  workflow: inventory-agent
  experiment: planning_v1
  metricRef: on_time_shipment_rate@1
  targetPercent: 97
  guardrail: cancellation_rate@1
  maxAiCostPerEligibleOrderUSD: 0.20
  linkage: project_scoped_order_key
```

### What can be retrieved from each source?

- **Order records.** A project-scoped pseudonymous key can connect a mature order to assignments and AI requests. Aggregate calls per order before joining. Preserve all eligible orders, including those with no calls. Use assignment for the primary comparison and adoption as a separate measure.
- **Grouped counts.** Map numerator, denominator, period and comparable segments. Compute percentages from summed counts. The [dashboard exercise](examples/README.md) uses this path. It supports descriptive comparisons only.
- **Percentage alone.** Display the reported percentage at its original grain. Do not average it across periods, infer order counts or claim per-order attribution.
- **Definition alone.** Keep the approved meaning and show that observations are unavailable until a source is connected.

A failing source must never turn into a zero value. Every approved Superset dataset carries a metric ID and version, observation period, last successful refresh, coverage and evidence label. Keep business targets separate from observed baselines.

## Alternatives

- **Manual definitions only** minimize dependencies but force each new customer to reconstruct measures.
- **Automatic publication** reduces review effort but risks silently choosing the wrong denominator or join.
- **BI-only definitions** simplify chart authoring but make it harder to reuse identical definitions across tools and AI experiments.

## Security and privacy

Keep connections, uploads, linkage keys and approval rights scoped to the project. Use least-privilege read-only database identities and bounded queries. Treat generated SQL and imported files as untrusted. Disable spreadsheet macros and external references. Apply file limits, retention rules and redaction to previews. Do not send data to a model without explicit authorization. Restrict dashboards to approved aggregates.

## Pilot acceptance criteria

- An analyst can reach the same KPI through a discovered draft and a supplied definition. Both paths reconcile with the owner's reference counts before publication.
- The sample extract yields 90% for control and 94% for agent access. A percentage-only file cannot produce a combined rate or an uplift claim.
- Duplicate rows, missing outcomes, revoked access and schema changes produce actionable warnings or blocked publication. A corrected upload cannot double-count an order.
- The owner can reuse a KPI across two workflows with different targets. A new formula leaves existing dashboards pinned to the previous version.

## Open questions

Who can approve a KPI when the business owner is outside OpenShift AI? Which existing catalog can host the definition references? Which customer BI system should inform the first adapter?

## Reviews

Pending community review.
