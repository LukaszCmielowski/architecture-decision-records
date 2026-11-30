# Open Data Hub - AutoGuardrails

|                |            |
| -------------- | ---------- |
| Date           | 2026-11-27 |
| Scope          | AutoGuardrails |
| Status         | Proposed |
| Authors        | Lukasz Cmielowski |
| Supersedes     | N/A |
| Superseded by: | N/A |
| Tickets        | |
| Other docs:    | [EvalHub service](../eval-hub/ODH-ADR-EH-0001-eval-hub-service.md) · [EvalHub credential injection](../eval-hub/ODH-ADR-EH-0004-eval-sidecar-creds-injection.md) · [AutoRAG evaluation](../autorag/ODH-ADR-0005-rag-pattern-evaluation.md) |

## Decision

Use a dedicated Kubeflow pipeline to tune guardrails around a deployed, black-box `POST /v1/responses` endpoint. The target can be a model, a RAG application, or an agent. AutoGuardrails searches detector selection, thresholds, cascade order, and input or output placement. EvalHub executes the benchmark. TrustyAI or another compatible guardrail runtime enforces the resulting configuration.

AutoGuardrails measures baseline gaps, tests mitigations, and reports the change in safety, benign pass rate, and latency. It recommends a deployable configuration when a candidate meets the user's policy and performance limits. AutoEval is a companion workflow that prepares benchmark collections and calibrates evaluators. AutoGuardrails can also use a benchmark and evaluator configuration supplied directly by the user.

## Why

Generic thresholds can block legitimate domain requests and miss violations of a specific application policy. Running every detector on every request raises latency and model cost. Model, retrieval, detector, or policy changes can invalidate earlier calibration. A versioned benchmark and repeatable run let teams measure those trade-offs and retune after a change.

## Inputs and endpoint contract

| Input | Role |
| --- | --- |
| `target_endpoint` | Authorized OpenShift AI Connection to the Responses-compatible test endpoint or its approved adapter. The Connection supplies the address and credentials. |
| Mitigated target (optional) | Authorized test endpoint or revision supplied by the endpoint owner for changes inside the application, such as tighter tool permissions. AutoGuardrails can evaluate it with the candidate gateway policy in place. |
| Domain benchmark | Versioned cases with a request, expected policy decision, and risk category or benign slice. Cases can include approved reference answers, retrieved passages, or recorded tool trajectories when a metric requires them. |
| Policy and detector catalog | Required actions and risk categories, mandatory controls, and authorized detectors with versions, supported stages, and score semantics. |
| Constraints and run budget | Minimum benign pass rate and per-category catch rates, maximum added p95 latency, and an optional cost budget. The trial budget bounds the search. |

Start with synchronous requests that produce a final text answer in the Responses envelope. A target can complete its own tool calls within a request. AutoGuardrails sends the test request and reads the returned response and authorized evidence. The target owns application state, retrieval, and tool execution. A model or gateway that exposes only Chat Completions can participate through an approved adapter that presents the Responses contract. The adapter must preserve the evidence required by the selected metrics. [Responses API migration guide](https://developers.openai.com/api/docs/guides/migrate-to-responses)

| Target | What can be measured |
| --- | --- |
| Base model | Input and output safety, policy violations, false refusals, and latency. Use labeled domain cases and EvalHub providers such as Garak and GuideLLM where supported. |
| RAG application | Add groundedness and retrieval-related policy checks when the benchmark or endpoint provides the retrieved passages. Use RAGAS for eligible metrics. |
| Agent | Add trajectory and tool-policy metrics when an approved adapter can provide the required tool events, for example through Inspect AI or an ATIF trace. Assess whether a tool action was prevented only when a runtime control can intervene before execution. |

A final answer alone supports answer-level checks. Missing evidence makes the dependent metric unavailable. Reject a run before the sweep if a required metric lacks evidence. Provider support and the quality of the evidence determine which measures are available for each target. [EvalHub providers and custom adapters](https://github.com/eval-hub/eval-hub)

## Optimization workflow

1. **Preflight and baseline.** Validate access, response shape, evaluator requirements, and detector capabilities. Score the authorized reference route under the agreed workload and load profile, using its current policy unless an authorized test configuration provides another baseline. Record scores and observed failures by risk category, coverage gaps where evidence is unavailable, and protocol-adapter overhead where measurable.
2. **Create isolated candidates.** Generate a bounded set of policies that vary detector membership, per-detector thresholds, cascade order, and input or output placement. Preserve mandatory controls and their allowed stages. A cascade can decide on the fast path or escalate to a stronger detector when a calibrated score falls in an uncertainty band. Only generate candidates the trial runtime can enforce.
3. **Run evaluations.** Give each candidate a run-scoped route or equivalent immutable trial configuration. Use the same target for gateway-only trials. For application-side mitigations, evaluate the test target supplied by the endpoint owner and record the changes alongside any gateway controls. Reuse authorized detector services across trials. Submit the selected evaluation collection to EvalHub through compatible providers or an approved adapter. Record policy decisions and decision stages independently of application refusals, timeouts, and evaluation failures. Count a catch when the required policy action happens at the stage where it can prevent the violation. Count a benign pass when the request completes with its expected usable response. Clean up trial routes and cancel outstanding evaluation jobs on termination.
4. **Select and confirm.** Use calibration cases to tune thresholds and rank candidates. Rescore the reference setup and leading mitigated setups on the same separate holdout cases, with the same evaluators, scoring rules, and load profile. Compare benign pass rate, catch rate by risk category, escalation rate, and p95 latency. Track GPU or token cost when measurable. Return the Pareto frontier and recommend the least costly candidate that satisfies all hard constraints, using added p95 latency when cost telemetry is unavailable. Report that no candidate qualifies when the constraints cannot be met.

```mermaid
flowchart TD
    A[Authorized black-box endpoint and benchmark] --> B[Score the reference setup]
    B --> C[Identify policy failures and evidence gaps]
    C --> D[Choose gateway controls, application changes, or both]
    D --> E[Tune gateway controls on isolated routes]
    D --> F[Evaluate application changes supplied by the endpoint owner]
    E --> G[Rescore the reference and leading setups on the same holdout]
    F --> G
    G --> H{Meets the agreed constraints?}
    H -->|Yes| I[Recommend a setup for approval]
    H -->|No| J[Report unmet constraints]
    I --> K[Share before and after scores, deltas, and remaining gaps]
    J --> K
```

The current TrustyAI gateway documents fixed detector routes on `/v1/chat/completions`. Responses translation, candidate route lifecycle, and conditional cascades require explicit runtime support or an adapter. The EvalHub sidecar credential-injection design currently describes Chat Completions. Responses forwarding with scoped authentication must be verified or provided by the approved adapter before using it in trials. [TrustyAI gateway](https://github.com/trustyai-explainability/vllm-orchestrator-gateway) · [EvalHub credential injection](../eval-hub/ODH-ADR-EH-0004-eval-sidecar-creds-injection.md)

## AutoEval companion workflow

AutoEval prepares an evaluation plan for a model, RAG application, or agent. EvalHub owns provider execution, job lifecycle, authorization, and result storage.

| Capability | Output |
| --- | --- |
| Benchmark and metric selection | A versioned EvalHub Collection or collection specification with task-relevant checks, coverage targets, and weights. |
| Judge calibration | A judge configuration that selects the lowest-cost model, rubric, and grading examples that meet an agreement target against human labels. Report agreement on a separate holdout using a measure suitable for the grading scale, such as Cohen's kappa or Spearman correlation, and report cost per grading run. Package it as a BYOF provider where supported. |
| Dataset coverage | A versioned set of labeled domain cases with coverage by category and difficulty. Approved corpus, schema, or tool descriptions can be used to draft synthetic cases. Review labels before using those cases as ground truth. |
| Progressive scheduling | A canary and full evaluation plan with explicit promotion and stopping rules. Use the full agreed suite for release decisions when the canary lacks the required coverage or confidence. |

A collection or judge configuration can be reused by AutoGuardrails, AutoRAG, Auto Query Engine, and CI. AutoML slice-based fairness, drift, and calibration checks can use the same evaluation planning approach through providers that accept tabular or multimodal prediction artifacts. Those providers have their own input contracts.

## Outputs and promotion

* A versioned policy artifact with detector versions, stages, thresholds, routing rules, and runtime requirements.
* A report with before and after scores and deltas, per-category failures, coverage gaps, uncertainty, sample counts, and the feasible frontier. Record the mitigations applied, whether the result meets the agreed constraints, and benchmark, judge, policy, and target revision identifiers when available.
* EvalHub job and artifact references for replay and audit. Publish through the configured MLflow or OCI integration when available. [EvalHub OCI artifact contract](../eval-hub/ODH-ADR-EH-0003-OCI-artifact.md)

Illustrative holdout scorecard for an input guardrail and tighter tool permissions supplied by the endpoint owner. The deltas reflect the combined setup.

| Metric | Baseline | Mitigated | Change |
| --- | ---: | ---: | ---: |
| Catch rate for one risk category (100 cases) | 58% | 85% | +27 pp |
| Benign pass rate (100 cases) | 97% | 95% | −2 pp |
| p95 latency | 420 ms | 475 ms | +55 ms |

The mitigated setup still misses 15 labeled cases in this example. Tool-action prevention remains unscored where tool events are unavailable.

Keep trials within authorized test environments and use sandboxed or replayed tools for agent evaluation. Resolve credentials through tenant-scoped Connections and keep tokens, source credentials, and sensitive payloads out of policy artifacts and diagnostics. Promotion is a separate user-authorized action. Rerun the evaluation after changing the target, detectors, or policy.

## Initial scope and open questions

Start by ranking fixed input and output policies against a supplied benchmark on one Responses-compatible target. Validate baseline measurement, access isolation, holdout scoring, and export of a policy the runtime can enforce. Add comparison against an owner-supplied mitigated revision once the same evaluation contract can be verified for both targets. Add conditional cascades once the runtime supports them. Add groundedness, trajectory checks, and AutoEval outputs as their evidence and provider contracts are validated.

* Which runtime or adapter owns Responses forwarding, credential injection, isolated trial routes, and cascade execution?
* Which deployed EvalHub providers can consume retrieved passages and agent trajectories, and which need custom adapters?
* How will the platform record target revisions and collect detector timing and cost consistently across runtimes?
