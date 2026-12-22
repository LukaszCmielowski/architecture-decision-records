# Open Data Hub — Knowledge Base Observability and Health Assessment for RAG

| Field | Value |
| --- | --- |
| Date | 2026-12-22 |
| Scope | Proposed OpenShift AI capability for monitoring existing RAG knowledge bases |
| Status | Proposed |
| Authors | [Lukasz Cmielowski](https://github.com/LukaszCmielowski) |
| Supersedes | N/A |
| Superseded by | N/A |
| Tickets | None assigned |
| Other docs | [Data Connect Hub](../data-connect-hub/ODH-ADR-0001-data-connect-hub.md), [Data Registry](../data-registry/ODH-ADR-DR-0001-data-registry.md), [EvalHub](../eval-hub/ODH-ADR-EH-0001-eval-hub-service.md) |

## What

We propose **read-only monitoring of existing knowledge bases** in OpenShift AI. A knowledge owner should be able to tell whether searchable content matches an approved source, whether retrieval quality has changed, which applications may be affected and whether a customer-managed fix worked.

The customer owns ingestion, indexing and deployment. OpenShift AI would register a monitoring configuration, collect permitted evidence, run evaluations through EvalHub, report findings and alert the responsible team. The monitor has no write access to customer sources or indexes and cannot trigger an ingestion pipeline.

## Why

A customer may split, transform, filter or combine documents before indexing them. Rebuilding that index without knowing the original process could break retrieval or expose restricted content. A successful storage connection alone says little about the answers an application will give.

In the simulated support example, 980 of 1,000 expected documents are current. Twelve have older revisions and eight are missing. Yet 9 of 50 benchmark questions fail to retrieve the required revision. These measurements answer different questions. The inventory shows the extent of the discrepancy. The benchmark shows how often it matters for a specific workload.

## Goals

- Monitor customer-built knowledge bases without prescribing how customers build them.
- Separate source freshness, retrieval quality and observed application exposure.
- Show evidence, coverage, detection time, owner and a recommended investigation for each finding.
- Retain comparable runs and verify recovery independently after the owner acts.

## Non-goals

Automatic refresh, re-embedding, reindexing, deletion, access-policy changes, release approval, publication, rollback and retirement are outside this component. A recommendation or alert must never invoke those operations. Matching a source revision also cannot prove that the source itself is factually correct.

## How

### Register a monitor

Start with an authorized connection in **Data Connect Hub (DCH)**. Select the expected document collection in **Data Registry**. Then associate an existing vector store exposed through **AI asset endpoints**, a retrieval endpoint, or both. The registry identifies the source collection. The vector store represents what an application can search. Neither implies a verified mapping to the other.

Save project-scoped references, the customer's inclusion and exclusion rules, document ID and revision mapping, connected applications, owner, evaluation dataset, freshness tolerance and check schedule. Allow partial configurations. Only enable checks supported by the available evidence.

~~~mermaid
flowchart LR
    DR[Data Registry volume] -->|Source reference| S[Source inventory]
    DCH[Authorized DCH connection] -->|Read metadata| S
    VS[Vector store or owner export] -->|Read metadata| I[Indexed inventory]
    S --> C[Compare IDs and revisions]
    I --> C
    R[Retrieval endpoint or approved traces] -->|Results and citations| E[EvalHub evaluation]
    B[Versioned benchmark] --> E
    C --> H[Knowledge base health]
    E --> H
    H --> F[Dashboard and findings]
    F --> N[Notify customer owner]
    N -->|Owner requests verification| V[Repeat read-only checks]
    V --> C
    V --> E
~~~

### Responsibilities and reuse

| Component | Proposed responsibility |
| --- | --- |
| Data Registry and DCH | Discover the source volume and obtain permitted source metadata through the referenced connection. The monitor records its own observation times. |
| Vector store adapter | Read an authorized inventory or a customer-provided manifest. Collapse chunks to document revisions using the customer's mapping. Endpoint discovery alone does not establish inventory coverage. |
| Monitoring service | Schedule checks, submit EvalHub jobs, persist findings and compare runs. Store observations separately from customer infrastructure. |
| Custom [EvalHub provider](https://github.com/eval-hub/eval-hub-sdk) | Reconcile inventories, evaluate revision-aware retrieval and citation checks, and return counts, denominators, evidence and exclusions. |
| [EvalHub community Ragas adapter](https://github.com/eval-hub/eval-hub-contrib/tree/main/adapters/ragas) | Evaluate permitted question, response, retrieved context and reference datasets. A separate collector must obtain these records from the application or an approved export. |
| OpenShift AI Dashboard and Prometheus | Show per-monitor history, findings and ownership. Export aggregate operational metrics and alert on policy breaches. Keep document identifiers out of metric labels. |

For the pilot, submit evaluation jobs on demand or from a scheduled Kubernetes job. Use deterministic document checks before introducing model-based scoring. Evaluate [OpenInference](https://github.com/Arize-ai/openinference) for optional retrieval traces and [Evidently](https://github.com/evidentlyai/evidently) for changes in query demand after the pilot.

### Distinguish a stale index from a retrieval failure

Compare complete inventories at a recorded point in time, allowing for the customer's normal ingestion delay. Use a stable source identifier and an agreed revision or content digest. Count each in-scope document once. A source file hash and a transformed chunk hash are not directly comparable.

| Available evidence | What the monitor can establish |
| --- | --- |
| Source inventory only | Source changes and overdue reviews. Index freshness remains unknown. |
| Comparable complete inventories | Current, outdated and missing documents. Report unexpected indexed IDs separately. Confirm a withdrawal before reporting deleted content as still searchable. |
| Partial scan, permission failure or incompatible IDs | Show coverage and last successful comparison. Suppress unsupported absence and deletion claims. |
| Retrieval results with revision-aware references | Whether the expected evidence appears in the first K results. A miss may be caused by ranking, filtering or permissions. It does not prove absence from the index. |
| Answer text only | Evaluate against approved reference answers where available. Withhold retrieval and citation claims. |
| Authorized application traces with versioned citations | Identify sampled answers citing outdated revisions. Report the sampling window and coverage separately from benchmark results. |

A customer may provide only a benchmark and a query endpoint. Such a monitor can detect retrieval regressions even when document-level freshness is unknown. An inventory match with poor retrieval should prompt investigation of ranking, filters or application configuration.

### Health metrics and decisions

| Metric | Calculation |
| --- | --- |
| Document freshness | Expected documents with a verified current searchable revision divided by expected in-scope documents. Report missing, outdated and unresolved counts alongside it. |
| Source lag | Time from a source revision becoming effective to its first verified appearance in retrieval. For pending revisions show elapsed age. Polling limits precision. |
| Current-source hit rate at K | Questions with at least one required current revision in the first K results divided by eligible benchmark questions. Report K, test set version and execution failures. |
| Recall at K | For each question, fraction of required evidence IDs found in the first K results, averaged across eligible questions. Include revision in the ID when testing freshness. |
| Stale citation rate | Answers citing at least one outdated revision divided by answers with fully resolvable citations. Show unanswered, uncited and unverifiable cases separately. |
| Knowledge gap rate | Reviewed questions lacking sufficient authorized source material divided by reviewed questions. A retrieval miss alone is a candidate for investigation. |

Record source snapshot, observation time, endpoint, benchmark revision, evaluator configuration, caller role and sample size. Compare like-for-like evaluations. Empty denominators yield **Unknown**. Show **Partial visibility** when required evidence is missing. A failed check run must never clear an existing finding.

Use owner-defined thresholds and severity by dimension. A confirmed unauthorized retrieval is **Critical** regardless of average quality. Show a **Degraded** state for an observed policy breach, even if other dimensions are unknown. Mark a monitor **Healthy** only when its required checks are current, sufficiently covered and passing.

### Owner handoff and verification

Group related findings into one incident. Show affected document references, known consumers, evaluation examples, last successful check and the responsible team. Distinguish applications connected to an affected index from applications with observed failures. Send a scoped notification with a link to the evidence. The customer investigates and decides how to remediate in its own environment.

Keep the finding open until a new check confirms recovery. Re-evaluate against the same benchmark and the current authorized inventory. If the source scope or benchmark changed, indicate the change and establish a new baseline where needed. Record the verification run and preserve the original evidence under the retention policy.

## Alternatives

- **Manage the indexing lifecycle inside OpenShift AI.** This requires control over parsing, embedding, access policies and release procedures that customers may keep external.
- **Monitor vector counts alone.** Inexpensive, but chunk counts can change independently of document coverage and revisions.
- **Use benchmark scores alone.** Useful for opaque endpoints, but insufficient to diagnose source divergence or measure production exposure.

## Security and privacy considerations

Use least-privilege identities scoped to each source and project. Require explicit permission for test traffic and restrict probes to non-mutating retrieval paths. Use approved exports for agents with side effects. Keep credentials in existing connections. Default to metadata and opaque IDs. Require authorization, redaction and retention limits for query content, excerpts and traces. Restrict detailed findings to authorized viewers. Send no document text in alerts.

## Risks and pilot criteria

Pilot one registered volume, one customer-managed store and two applications. Agree on expected coverage, test identities, freshness tolerance, evaluation cadence and cost limits. Use synthetic fixtures to verify the following.

| Exercise | Acceptance evidence |
| --- | --- |
| Compare 1,000 expected documents against an owner manifest | Report 980 current, 12 outdated and 8 missing. Duplicate chunks do not inflate counts. |
| Evaluate 50 single-reference questions at K = 5 | Report 41 current-source hits, 6 answers citing old revisions and 3 with no source. Show the two application results separately. |
| Remove inventory visibility or fail a scan | Report unknown freshness and retain previous findings. Continue eligible endpoint tests. |
| Owner repairs the external pipeline | Repeat checks, show before and after, and close only verified findings. Audit logs show no monitor writes to source or index and no pipeline triggers. |
| Return restricted evidence to a test identity | Raise a critical finding without disclosing the restricted content in the alert. |

## Open questions

- Which connectors and vector stores expose stable document revisions and complete inventories? Which require owner exports?
- Which application endpoints support safe test requests, and which teams can supply approved traces?
- Where should project-scoped findings and alert destinations be configured?

## Reviews

Pending community review.
