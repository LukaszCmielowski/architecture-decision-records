# Open Data Hub — AI Impact Observability

| Field | Value |
| --- | --- |
| Date | 2026-12-22 |
| Scope | Proposed OpenShift AI component for business KPIs and AI consumption |
| Status | Proposed |
| Authors | [Lukasz Cmielowski](https://github.com/LukaszCmielowski) |
| Supersedes | N/A |
| Superseded by | N/A |
| Tickets | None assigned |
| Other docs | [Component observability](../operator/ODH-ADR-Operator-0010-Observability-component%20metrics%20scraping.md), [MaaS showback](../models-as-a-service/ODH-ADR-MAAS-0001-logs-based-showback.md), [AI Gateway metering](../ai-gateway/ODH-ADR-0001-Tokenomics.md), [Data Connect Hub](../data-connect-hub/ODH-ADR-0001-data-connect-hub.md) |

## What

We propose **AI Impact Observability** as a separate component that connects AI consumption to business outcomes. A product manager should be able to select a workflow, compare outcomes with and without an AI feature, inspect the cost and quality trade-offs, and identify the next change to test.

The proposed decision is to pilot a governed analysis dataset with **Apache Superset** for dashboard creation and viewing. Business owners would approve KPI definitions. The component would maintain a versioned catalog, associate each KPI with one or more AI workflows and check what the data can support. A customer-managed Superset instance would own charts and layouts. A pilot would establish whether to invest in a supported integration.

## Why

A team can see how many tokens its inventory agent consumed. That does not tell the team whether customers received their orders on time. Rising AI use and rising fulfillment rates could both reflect a quieter sales period or a change in product mix.

The warehouse example from [Auto Query Engine](../auto-query-engine/ODH-ADR-0001-auto-query-engine.md) illustrates the distinction. An agent might count available laptops more accurately in a benchmark. The business question is whether giving planners access to that agent increases the share of eligible orders shipped by the original promise date, without increasing cancellations or cost beyond an agreed limit.

## Goals

- Let a business owner reuse an existing KPI, define one explicitly or review an automatically discovered candidate.
- Keep each KPI definition independent of the AI workflow, comparison group, target and guardrails chosen for a specific analysis.
- Connect outcomes to AI adoption, requests, tokens, estimated cost, latency, failures and application or model version.
- Give analysts a reusable dashboard they can tailor and publish to authorized viewers.
- Distinguish an observed association from an estimated effect. Surface testable improvements and track their outcomes.

## Non-goals

Replacing operational monitoring, MaaS usage dashboards, billing, experiment assignment or the customer's warehouse. Automatically changing models, prompts or traffic allocation is out of scope. The pilot does not require Auto Query Engine or a new cluster-wide Superset installation.

## How

```mermaid
flowchart LR
    B[Approved business source or upload] --> C[Discover or define KPIs]
    C --> D1[Owner reviews formula and sample results]
    D1 --> K[Versioned KPI catalog]
    K --> M[Bind KPI version to an AI workflow]
    M --> J
    B --> O[Collect historical and current observations]
    K --> O
    O --> J
    A[Application assignment and exposure events] --> J
    U[Authorized AI usage and pricing data] --> J
    J[Project-scoped analysis job] --> Q{Data quality checks}
    Q -->|Pass| V[Approved aggregate SQL views]
    Q -->|Fail| W[Withhold comparison and report gaps]
    V --> S[Apache Superset]
    S --> D[Analyst builds and publishes dashboard]
    D --> P[Product owner reviews results]
    P --> H[Propose a change and a comparison plan]
    H -->|Next experiment| A
```

### How customers provide their KPIs

A **definition** says what counts. An **observation** records the value for a particular period and population. Importing a percentage without its denominator limits what the dashboard can calculate. The [Business KPI Catalog proposal](ODH-ADR-0002-business-kpi-catalog.md) describes the source options, validation and approval process.

1. **Bring a source.** Select an authorized Data Connect Hub connection, register a read-only query, or upload a CSV or Excel extract. Reuse a previously approved definition when available.
2. **Confirm the measure.** Review proposed KPIs or enter one directly. Preview the formula, eligibility rules, source fields, sample counts and comparison with a trusted report. Only the business owner can approve publication.
3. **Associate an application.** Select the KPI version and workflow. For example, a shipping manager could assess the inventory agent against an illustrative 97% on-time shipment target, with cancellation rate as a guardrail and a USD 0.20 AI cost limit per eligible order. The target is independent of the control group's observed rate.
4. **Refresh and publish.** Backfill approved history, then refresh scheduled sources or accept replacement extracts. Present the source, definition version, data freshness and evidence label with each dashboard. Route unlinked totals to a descriptive trend view.

### Component boundaries

| Responsibility | Proposed owner |
| --- | --- |
| KPI meaning, sign-off and source records | Business owner and system of record |
| Candidate discovery, catalog versions and refresh | AI Impact Observability, with optional Auto Query Engine assistance |
| Read-only access to business tables | Data Connect Hub (DCH) or an approved warehouse connection |
| Eligibility, experiment assignment and actual use | Application or experiment service |
| Request counts, token counts and metering | Authorized MaaS or AI Gateway export, where available |
| Linkage, quality checks, estimates and evidence labels | AI Impact Observability |
| Chart authoring, dashboard layouts, filters and publication | Apache Superset |
| Job failures, refresh lag and coverage alerts | Existing platform observability |

A scheduled job reads permitted inputs, reconciles them and publishes versioned aggregate views in a project-controlled SQL store. Superset reads those views with a restricted connection. The job uses a separate destination writer. DCH does not need to write data or provide a Superset driver. The pilot can start with curated extracts while the integration contracts are validated.

### How an AI request relates to an outcome

1. **Pin the KPI and comparison.** Use the approved definition and record a minimum meaningful improvement, comparison plan and guardrails before collecting outcomes. For the pilot, one eligible order is one unit and the original shipping deadline is fixed at assignment.
2. **Record assignment and exposure separately.** The application emits project, workflow, pseudonymous order key, assignment time, experiment, variant and pre-existing segment. Record actual AI use, timestamps and request references separately. Include control orders and assigned orders where nobody used the agent.
3. **Reconcile consumption.** Link requests through an application-provided mapping scoped by project and workflow. Do not assume existing gateway logs contain business keys. Deduplicate repeated delivery of the same request event. Count distinct billable retries and aggregate all linked requests per unit before joining outcomes. Record unmatched or shared costs separately unless an allocation rule is approved.
4. **Close the outcome window.** Count each mature order once. Include cancellations in the denominator and track them separately. Pending deadlines and missing source records are different states. Show freshness, coverage, exclusions and backfills. Suppress effect estimates when completeness, assignment or linkage checks fail.
5. **Publish comparable measures.** Derive rates from summed counts. Keep model quality scores separate from business KPIs. Label costs with currency, scope, price source and effective date. Report budget units separately unless a validated currency conversion exists. Never interpret missing usage as zero spend.

### What the dashboard may claim

| Evidence | What viewers see | Decision it supports |
| --- | --- | --- |
| Usage only or incomplete linkage | Consumption, coverage and missing inputs | Repair instrumentation |
| Aggregate KPI history only | Trends at the supplied grain, with no per-order attribution | Identify data gaps and candidate comparisons |
| Observational comparison | Trends, segment differences and correlations with sample sizes | Identify a hypothesis to test |
| Valid randomized comparison | Estimated change in the primary KPI, uncertainty, guardrails and incremental cost | Review whether to expand, change or stop the feature |

For a randomized pilot, define eligibility, assignment unit, analysis window, sample size and stopping rule before launch. Compare all eligible units by assigned variant, including unused offers. Check allocation ratios, missing outcomes, contamination and overlap between groups. If planners share decisions, randomize at an appropriate cluster level and use cluster-aware uncertainty estimates. If these checks fail, downgrade the evidence label. A before-and-after chart alone cannot establish lift.

Compute the absolute difference in KPI rates in percentage points. For a valid comparison, estimate incremental successes as the rate difference multiplied by the treatment population. Divide the difference in per-unit AI costs by the positive rate difference to estimate AI cost per additional success. Withhold that ratio when the effect is uncertain around zero or spend is incomplete. A positive effect does not establish net return without outcome value and implementation costs.

### Dashboard building with Apache Superset

Start with a reusable **AI impact** dashboard template. Analysts sign in to Superset, select the approved dataset, build or edit charts in Explore, arrange the dashboard, configure shared filters and publish it. Viewers open the published dashboard from OpenShift AI. Evaluate embedded viewing with the Superset Embedded SDK after access testing. Authoring remains in Superset.

| Dashboard section | Question | Suggested visualization |
| --- | --- | --- |
| Business outcome | Did the KPI move enough to matter? | Baseline and comparison rates, target, absolute difference, interval and evidence label |
| AI consumption | What did the feature consume? | Adoption, tokens per order, cost per order, latency and failure trends |
| Opportunities | Where should we investigate? | Segment comparison of KPI change versus incremental spend, with volumes and guardrails |
| Evidence | Can we trust this result? | Assignment counts, join coverage, missing outcomes, freshness and metric version |

Filter by workflow, experiment, date and eligible pre-assignment segments. Keep both arms in the comparison. Treat model version and actual usage as diagnostic filters when determined after assignment. Do not carry a full-population effect estimate into a filtered subgroup. Serve precomputed estimates only for approved slices and label other views exploratory.

See the [dashboard exercise](examples/README.md) for a synthetic dataset, a SQL query and a suggested improvement experiment.

## Alternatives

- **Extend operational dashboards.** Reuses existing tooling for service health and usage. Business outcomes need separate data ownership, delayed joins and comparison logic.
- **Build a custom dashboard editor.** Offers a fully integrated user experience but duplicates charting, layout and authoring features.
- **Publish SQL views only.** Supports existing BI tools with little platform coupling. Retain this interface even if the pilot selects Superset for the shared experience.

## Security and privacy considerations

Authorize every source independently. Use project-scoped identities, approved aggregate views and database-enforced isolation. Exclude prompts, responses, direct customer identifiers and request IDs from dashboards. Keep linkage keys in restricted storage with a defined retention period. Suppress small or reconstructable groups. Restrict exports, cache scope and dataset editing. Avoid per-order or per-request labels in operational metrics.

For embedded viewing, the host backend must check project membership before issuing short-lived, dashboard-scoped guest tokens. Restrict embedding origins. Keep service credentials server-side. Test cross-project access, cached results, downloads and filter bypass before enabling embedding. A dashboard filter is a presentation control, not an authorization boundary.

## Risks and pilot decision

Start with one workflow, one business owner and one comparison. Require reconciliation against the business source and metering totals, including unused assignments, retries and unmatched requests. Verify that an analyst can build a second chart without engineering changes, an unauthorized project cannot view the results, and an incomplete dataset suppresses uplift claims.

Measure analyst setup time, decision usefulness and operating cost. Proceed beyond the pilot only if the team can explain an observed result, propose a measurable intervention and evaluate it with the correct evidence label. A finding that AI does not improve the KPI is a useful outcome.

## Open questions

- Which application can emit a stable, privacy-preserving mapping between eligible decisions, AI calls and outcomes?
- Which team owns the warehouse views, pricing history, Superset instance and access reviews?
- Which outcomes justify the experiment cost, and what guardrail breaches should stop the rollout?

## References

- [Apache Superset dashboard authoring](https://superset.apache.org/user-docs/using-superset/creating-your-first-dashboard/)
- [Superset dashboard import API](https://superset.apache.org/developer-docs/api/import-dashboard-s-with-associated-charts-datasets-databases/)
- [Superset embedding and guest access](https://superset.apache.org/docs/using-superset/embedding/)
- [Superset production security](https://superset.apache.org/admin-docs/security/securing_superset/)
- [Microsoft Research on trustworthy experiment data](https://www.microsoft.com/en-us/research/articles/data-quality-fundamental-building-blocks-for-trustworthy-a-b-testing-analysis/)

## Reviews

Pending community review.
