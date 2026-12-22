# Open Data Hub — Knowledge Base Lifecycle Management for RAG

| Field | Value |
| --- | --- |
| Date | 2026-12-22 |
| Scope | Knowledge Base Management for OpenShift AI |
| Status | Proposed |
| Authors | [Lukasz Cmielowski](https://github.com/LukaszCmielowski) |
| Supersedes | N/A |
| Superseded by | N/A |
| Tickets | None assigned |
| Other docs | [AutoRAG](../autorag/ODH-ADR-0001-autorag.md), [Data Registry](../data-registry/ODH-ADR-DR-0001-data-registry.md), [Catalogs and registries](../ODH-ADR-0008-align-catalogs-and-registries.md) |

## What

We propose managing a **knowledge base as a versioned, project-scoped AI asset** that multiple retrieval-augmented generation (RAG) applications can share. A knowledge owner could refresh content, compare a candidate with the published version, approve a release and roll it back without redeploying each application.

Pilot a dedicated lifecycle component that coordinates existing platform services. Keep the published version available while a candidate is built and tested. Apply deletions and access restrictions independently of the release schedule.

## Why

Suppose a support assistant and a field service agent both use the same product manuals. A new manual corrects a critical specification. A second manual is withdrawn. Today a team maintaining separate indexes must determine which assistants picked up the correction, whether they still cite the withdrawn document and whether unrelated answers got worse.

With a shared knowledge base, the owner could withdraw the obsolete manual immediately, test the correction against questions from both teams and publish once. Each answer could identify the release and source revision used. The team could measure time to freshness, repeated indexing cost and retrieval regressions across consumers.

## Goals

- Give owners one view of source freshness, pending changes, quality, active consumers and release history.
- Reuse unchanged processing results when safe and record enough lineage to explain each release.
- Let teams verify a change before exposing it to applications and recover from a bad release.

## Non-goals

Replacing source systems, building a vector database, requiring a new registry service or running AutoRAG optimization on every document change. The pilot covers sharing within one project.

## How

### Separate the knowledge base from its releases

The **knowledge base** has a stable identity, an owner, source references, a refresh policy, an evaluation policy and a published version reference. Applications use that stable identity. A **release** has an immutable manifest identifying source revisions, parsing and chunking settings, embedding model revision, index location, retrieval settings and evaluation evidence. Approval and publication events record who acted and when.

The manifest describes what was built. Current access policy and withdrawals always determine what can be served. A historical manifest confers no right to retrieve historical content.

```mermaid
flowchart TD
    A[Source change or scheduled refresh] --> B[Identify changed and withdrawn documents]
    B --> C[Build isolated candidate]
    B --> D[Block withdrawn or restricted content across versions]
    C --> E[Compare with published version]
    E --> F{Quality and access checks pass?}
    F -->|No| G[Keep current release and report failures]
    G --> H[Correct content or tune with AutoRAG]
    H --> C
    F -->|Yes| I[Owner reviews evidence]
    I -->|Approve| J[Switch published version]
    I -->|Reject| G
    J --> K[Serve authorized results to applications]
    D --> K
    K --> L[Monitor freshness and retrieval quality]
    L -->|Regression| M[Revalidate previous release]
    M -->|Safe and compatible| J
```

### Refresh, publish and retire

1. **Connect and refresh.** Choose an authorized source and schedule. Compare source revisions with the last successful scan. Reprocess changed documents and reuse compatible artifacts. Rebuild affected indexes after incompatible changes such as a new embedding model. A failed scan must never imply that every missing document was deleted.
2. **Evaluate.** Run the same versioned questions against the candidate and current release. Include known corrections, unchanged topics, withdrawn documents and users with different access. Record retrieved sources and evaluator-qualified metrics following [AutoRAG pattern evaluation](../autorag/ODH-ADR-0005-rag-pattern-evaluation.md). For the first release, use owner-defined absolute thresholds. Missing evidence blocks publication.
3. **Publish.** Show the owner changes, failures, quality differences and affected applications. After approval, atomically switch the published reference only if the baseline is still current. Resolve the index and matching query configuration together once per request. A failed build or conflicting publication leaves the active reference unchanged.
4. **Monitor and recover.** Track source lag, last successful refresh, failed documents, retrieval quality and consumption by version. For rollback, recheck compatibility, current permissions, withdrawals and required corrections. If no safe version exists, suspend affected retrieval and notify the owner.
5. **Retire.** List dependent applications, prevent new bindings and migrate or remove existing bindings before retirement. Stop refresh jobs, revoke access and purge derived artifacts under the retention policy. Keep only permitted audit metadata.

### Responsibilities and reuse

| Area | Proposed responsibility |
| --- | --- |
| Source data | Reuse [Data Connect Hub](../data-connect-hub/ODH-ADR-0001-data-connect-hub.md) or existing connections for access. Reference Data Registry assets where available. |
| Release metadata | Prototype knowledge source support in the [MLflow asset registry architecture](../mlflow/ODH-ADR-ML-0001-consolidate-ai-asset-registries-on-mlflow.md). Its knowledge source design is pending. Validate versioning and atomic publication before selecting a backend. |
| Lifecycle component | Coordinate refresh jobs, change reports, approval, publication, consumer bindings, rollback and retirement. |
| Processing and storage | Evaluate [CocoIndex](https://cocoindex.io/docs/programming_guide/live_mode/) for incremental updates and Docling for parsing. Start with one existing vector store and isolated candidate indexes. |
| Optimization and evaluation | Use AutoRAG to explore alternative configurations on demand. Evaluate [EvalHub](../eval-hub/ODH-ADR-EH-0001-eval-hub-service.md) for running repeatable release checks. |
| Retrieval and outcomes | Pilot a Llama Stack integration that resolves the published release. Expose version identifiers to [AI Impact Observability](../ai-impact-observability/ODH-ADR-0001-ai-impact-observability.md) for optional outcome analysis. |

## Alternatives

- **Maintain an index per application.** Simple for a single consumer. Each team repeats refresh, evaluation and recovery work as adoption grows.
- **Update a shared index in place.** Uses less storage but exposes partially processed changes and makes regression comparison and recovery harder.
- **Adopt an end-to-end RAG platform.** [RAGFlow](https://ragflow.io/docs/use_cases) offers a useful reference for source synchronization and [pipeline validation](https://ragflow.io/docs/v1.1.0/test_run). A pilot would still need to establish how its identity, release and evaluation workflows fit OpenShift AI.

## Security and privacy considerations

Separate permission to manage, approve and query a knowledge base. Use scoped connection references and enforce caller authorization before retrieved text reaches a model. Invalidate affected caches and block withdrawn documents across active, candidate and retained indexes before asynchronous cleanup. Fail closed when authorization cannot be verified. Prevent direct index access that bypasses these checks. Exclude raw content and credentials from release metadata and operational logs.

## Risks and pilot criteria

Parallel indexes consume storage. Source change detection can miss updates, and a narrow benchmark can hide regressions. Start with one versioned document source, one vector backend and two agents sharing product manuals. Agree on freshness, quality and storage limits before the pilot.

| Pilot exercise | Evidence required |
| --- | --- |
| Correct a manual and refresh twice | Both agents cite the correction after one publication. The second unchanged refresh creates no duplicate chunks or new embeddings. |
| Introduce a retrieval regression or interrupt indexing | Publication is blocked and both agents continue using the approved release. |
| Withdraw a document and revoke a user's access, then attempt rollback | Neither cached retrieval nor rollback restores forbidden content. A safe previous release can be restored without redeploying either agent. |
| Compare incremental and full builds | Report time to freshness, embedding volume, peak storage and retrieval quality against the agreed limits. |
| Retire the knowledge base | Active dependencies are visible and scheduled work stops after consumers migrate. |

## Open questions

- Which supported registry and runtime combination can resolve the index and query configuration consistently during a release switch?
- Which connectors can report deletions and access changes within the required time, and when should stale sources be suspended?
- Which low-risk refreshes, if any, could qualify for automatic publication after the pilot?

## Stakeholder impacts

Knowledge owners approve content changes. Application teams supply representative questions and register dependencies. Platform operators manage storage, isolation and recovery. Data owners retain control of source access and retention.

## Reviews

Pending community review.
