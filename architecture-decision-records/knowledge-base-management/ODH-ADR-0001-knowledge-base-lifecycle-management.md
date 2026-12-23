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

We propose **read-only monitoring of existing knowledge bases** in OpenShift AI. A knowledge owner should be able to tell whether searchable content matches an approved source, whether retrieval quality has changed, which questions lose supporting evidence and whether a customer-managed fix worked.

Use a **Knowledge Base Health** benchmark collection in EvalHub. A proposed Python adapter would check document revisions and retrieval quality, with optional answer evaluation through the existing community Ragas adapter. The Dashboard would show where the evidence first diverged and what the owner can investigate.

[Open the interactive OpenShift AI mock](mock/index.html) locally in a browser. It uses synthetic data and requires no cluster. Start with **Investigate**, inspect an affected question, then use **Run health check** to simulate verification after an external repair.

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

Save project-scoped references, the customer's inclusion and exclusion rules, document ID and revision mapping, owner, evaluation dataset, freshness tolerance and check schedule. Allow partial configurations. Only enable checks supported by the available evidence.

~~~mermaid
flowchart LR
    DCH[Data Connect Hub] -->|Authorized access| S[Source inventory]
    DR[Data Registry] -->|Approved collection| S
    I[Index metadata or owner export] --> C
    S --> C
    T[MLflow traces or retrieval replay] --> R
    B[Versioned questions and references] --> R
    subgraph E[Proposed EvalHub collection]
        C[Check IDs and revisions]
        R[Score retrieval with ir-measures]
        A[Optional Ragas evaluation]
    end
    T -->|Answers and context| A
    B --> A
    C --> H[Compare with baseline and group findings]
    R --> H
    A --> H
    L[Optional owner import log] --> H
    H --> F[OpenShift AI Dashboard]
    F -->|Owner requests verification| E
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

### Extend EvalHub with a Knowledge Base Health collection

Use the [EvalHub Python Adapter SDK](https://github.com/eval-hub/eval-hub-sdk) to implement a provider with two deterministic benchmarks. Register the provider and collection through EvalHub configuration. The proposed names below describe new capabilities. Existing community adapters must be enabled and tested in the target deployment.

| Proposed check | Evidence and implementation | Result |
| --- | --- | --- |
| `inventory` | Compare a source snapshot with an index manifest on document ID and revision. Pilot [raghealth](https://github.com/vkk1978/raghealth) for stores with suitable chunk metadata. | Current, outdated, missing and unresolved document counts. Flag possible orphans and near duplicates for review. |
| `retrieval` | Score ranked revision IDs against owner-approved judgments with [ir-measures](https://ir-measur.es/en/latest/getting-started.html). Compare the same questions with a pinned run. | Recall@5, newly failing and recovered questions, empty results and stale citations. |
| Optional answer quality | Supply redacted questions, answers, retrieved context and references to the [Ragas adapter](https://github.com/eval-hub/eval-hub-contrib/tree/main/adapters/ragas). Record judge and embedding model versions. | Faithfulness, context precision and context recall, separate from revision-aware retrieval. A faithful answer can quote an old policy. |
| Optional failure diagnosis | Pilot [RAGChecker](https://github.com/amazon-science/RAGChecker) on a small approved sample with references and retrieved passages. This would require an additional integration. | Evidence missing from retrieval versus evidence the generator overlooked. Only owner records can corroborate an import failure. |

**Inventory compatibility.** The [raghealth metadata contract](https://github.com/vkk1978/raghealth/blob/main/guides/pipeline-metadata.md) uses a source identifier and embedding time. A source update after embedding suggests possible staleness. Prefer exact revision evidence when available. Keep chunk findings separate from document counts. Do not infer deletion from a failed read, treat similar chunks as conflicting facts or assume a connector exists for every store. For unsupported stores, accept a comparable owner manifest. Without either, limit the report to supported checks.

**Run contract.** Pass project-scoped references to immutable evidence, the test set version, the approved baseline run ID, access scope, cutoff and thresholds. Each check returns status, numerator, denominator, exclusions, evidence time and a restricted artifact of per-case results. Preserve job IDs and scorer versions with the MLflow run. Join findings by question and document revision within a common snapshot. Keep raw texts and traces out of metric labels. Incomplete or incompatible results have no comparison delta. Show optional checks as skipped or unavailable with a reason.

**Pilot order.** Begin with the two deterministic checks and a manifest. Validate raghealth against the same fixture before adopting a connector. Add Ragas only when the project has approved the judge, data access and cost. Reserve RAGChecker for cases where the inventories and trace comparison leave the failure unexplained. The mock uses the local benchmark and illustrates these integrations without invoking external evaluators.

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

### Establish a baseline from traces or approved documents

1. **Build a representative test set.** Sample authorized [MLflow traces](https://mlflow.org/docs/latest/genai/datasets/) across tasks, time windows and caller roles. Redact sensitive data, deduplicate and keep incident examples separate from the representative sample. If traces are unavailable, start with owner questions or generate candidates from approved documents.
2. **Label the expected evidence.** Use [MLflow expectations](https://mlflow.org/docs/latest/genai/assessments/expectations/) or a versioned relevance file to store owner-reviewed document IDs and revisions. A [retriever span](https://mlflow.org/docs/latest/genai/concepts/span/) captures the observed search results. Instrument the retriever to include stable source IDs and revisions. Record the original question, rewritten query, rank, filters and caller scope where permitted. Verify which retrieval step supplied the final context. Only explicit citations support claims about cited sources.
3. **Measure a trusted release.** Run the fixed set on an owner-approved index. Save the run ID, source and index snapshots, labels, cutoff, identity, retrieval configuration, scorer version and per-question results. For variable systems, repeat runs to estimate normal variation. With no trusted run, show **Baseline pending** and absolute health measures until the owner accepts a reference. A policy violation can still trigger a finding.
4. **Replay and compare.** Submit the same cases to the proposed EvalHub provider. Show the paired score difference, newly failing and recovered cases and exclusions. Keep the baseline fixed until explicit review. Treat changes in live question mix separately. When source revisions or permissions change, review labels and rerun both versions on comparable cases or start a new series. Never silently replace the baseline after a failed run.

For diagnosis, match failed expected IDs to the inventory first. If available, correlate affected IDs and timestamps with customer import events. Label an ingestion cause as unconfirmed without supporting evidence. If the correct revision was retrieved, check its presence in the final prompt and inspect generation and citation handling. Keep raw trace data within the authorized project and retention window.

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

### Dashboard investigation

Open a monitor under **Observe & monitor → Knowledge bases**. Report freshness and Recall@5 separately, with their denominators. Select a question to compare the approved revision with the retrieval trace and citation. Link the revision to the owner’s import event when available. Show a separate count for affected documents with no test coverage. Let the owner export the evidence and request a read-only check after an external fix.

For the pilot example, 100% baseline recall falls to 82% despite 98% document freshness. The rejected batch contains all 20 affected documents. Six tests return old revisions, three find no source, and eleven affected documents have no test. The example overrepresents known failures and cannot estimate production traffic.

### Owner handoff and verification

Group related findings into one incident. Show affected document references, failing examples, the last successful check and the responsible team. Only identify affected consumers when authorized traces or owner mappings support that claim. Send a scoped notification with a link to the evidence. The customer investigates and decides how to remediate in its own environment.

Keep the finding open until a new check confirms recovery. Re-evaluate against the same benchmark and the current authorized inventory. If the source scope or benchmark changed, indicate the change and establish a new baseline where needed. Record the verification run and preserve the original evidence under the retention policy.

## Alternatives

- **Run a dedicated scanner and dashboard.** A tool such as raghealth can surface index issues. A separate deployment would duplicate scheduling and reporting and would still need to correlate results with project permissions, benchmarks and traces.

- **Manage the indexing lifecycle inside OpenShift AI.** This requires control over parsing, embedding, access policies and release procedures that customers may keep external.
- **Monitor vector counts alone.** Inexpensive, but chunk counts can change independently of document coverage and revisions.
- **Use benchmark scores alone.** Useful for opaque endpoints, but insufficient to diagnose source divergence or measure production exposure.

## Security and privacy considerations

Use least-privilege identities scoped to each source and project. Require explicit permission for test traffic and restrict probes to non-mutating retrieval paths. Use approved exports for agents with side effects. Keep credentials in existing connections. Default to metadata and opaque IDs. Require authorization, redaction and retention limits for query content, excerpts and traces. Restrict detailed findings to authorized viewers. Send no document text in alerts.

## Risks and pilot criteria

Pilot one registered volume, one customer-managed store and a fixed set of reviewed questions. Agree on expected coverage, test identities, freshness tolerance, evaluation cadence and cost limits. Use synthetic fixtures to verify the following.

| Exercise | Acceptance evidence |
| --- | --- |
| Compare 1,000 expected documents against an owner manifest | Report 980 current, 12 outdated and 8 missing. Duplicate chunks do not inflate counts. |
| Evaluate 50 single-reference questions at K = 5 | Report 41 current-source hits, 6 answers citing old revisions and 3 with no source. Retain all 50 questions in the retrieval denominator and only the 47 cited answers in the citation denominator. |
| Remove inventory visibility or fail a scan | Report unknown freshness and retain previous findings. Continue eligible endpoint tests. |
| Remove import events but keep both inventories | Report confirmed discrepancies while leaving the ingestion cause unconfirmed. |
| Remove the baseline or change the reference labels | Show absolute measures and withhold the regression delta until comparable runs exist. |
| Omit the optional judge | Complete deterministic checks and show that answer quality was not evaluated. |
| Owner repairs the external pipeline | Repeat checks, show before and after, and close only verified findings. Audit logs show no monitor writes to source or index and no pipeline triggers. |
| Return restricted evidence to a test identity | Raise a critical finding without disclosing the restricted content in the alert. |

### Reproducible synthetic benchmark

The [local benchmark](benchmark/README.md) measures a clean reference index and two independent customer exports using the same 50 questions. An optional local MLflow replay reads 100 synthetic traces and reproduces the 18 percentage point drop from the reference to the faulty export. All nine new misses correspond to one simulated import rejection. Separate offline checks recover three questions by adding missing documents and six by replacing old revisions. SQLite FTS5 supplies retrieval results and [ir-measures](https://github.com/terrierteam/ir_measures) independently checks Recall@5. Each question expects exactly one document revision, so Recall@5 equals the current-source hit rate here. The degraded fixture has 41 hits in 50 questions and six stale citations among 47 cited answers. The clean fixture has 50 hits and no stale citations. These deliberately seeded failures validate the monitor logic only.

For broader coverage, use [Ragas synthetic test generation](https://docs.ragas.io/en/stable/getstarted/rag_testset_generation/) with approved documents and owner-reviewed references. Evaluate retrieval and generation separately. A faithful answer may still cite obsolete evidence. The local benchmark does not run the proposed EvalHub integration.

## Open questions

- Which connectors and vector stores expose stable document revisions and complete inventories? Which require owner exports?
- Which application endpoints support safe test requests, and which teams can supply approved traces?
- Where should project-scoped findings and alert destinations be configured?

## Reviews

Pending community review.
