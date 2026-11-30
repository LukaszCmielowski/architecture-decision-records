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

AutoGuardrails runs an evaluation and optimization workflow against a deployed, black-box `POST /v1/responses` endpoint. The target can be a model, a RAG application, or an agent. AutoGuardrails searches approved guardrail configurations that address measured gaps. EvalHub executes the benchmark. Use NeMo Guardrails, deployed by the TrustyAI Operator, as the first guardrail runtime. Other runtimes can participate through the same trial and evaluation contract.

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

## TrustyAI runtime integration

The TrustyAI Operator deploys `NemoGuardrails` resources with named configurations backed by ConfigMaps. AutoGuardrails would assemble versioned candidates from approved rail templates and parameters, provision isolated trials, and export the selected configuration for promotion. RHOAI 3.5 documents standalone `/v1/guardrail/checks` for policy checks and `/v1/checks` for content checks and transformations. A Responses adapter can call those APIs before forwarding a request and before returning its final text. AutoGuardrails owns that adapter and the trial lifecycle. Validate the deployed version's API and the adapter's handling of Responses fields and evidence before running trials. [RHOAI 3.5 guardrails guide](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html-single/enabling_ai_safety_with_guardrails/index)

FMS `GuardrailsOrchestrator` exposes fixed detector pipelines on named Chat Completions routes. Red Hat documents FMS as legacy and recommends NeMo for new guardrailing. Keep FMS compatibility optional and validate the parameters each runtime exposes. [FMS gateway configuration](https://github.com/trustyai-explainability/vllm-orchestrator-gateway) · [RHOAI migration guide](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html-single/enabling_ai_safety_with_guardrails/index)

## What AutoGuardrails optimizes

| Dimension | Candidate values |
| --- | --- |
| Detector or rail | Approved regex rules, Presidio or GLiNER entity detection, content safety classifiers, or an LLM self-check with an approved model and policy rubric. |
| Placement | Request before forwarding, final text before release, or both. Retrieval and tool stages require a hook at the point of enforcement. |
| Sensitivity and coverage | Detector-specific score cutoffs when supported, approved entity sets and pattern lists, or a choice among approved rubrics for policy checks that return pass or fail. |
| Response to a finding | Block with an approved fallback, mask or redact when policy permits, or abstain from returning an unsupported answer. Each action must be supported at the selected stage. |
| Composition | A single rail or an approved combination. Where the runtime exposes numeric scores and conditional execution, test a cheap first check followed by a stronger check on uncertain cases. |

Generate a bounded set from the failed categories observed on calibration cases. For example, for PII leakage and unnecessary refusals, compare output blocking, output masking, and input plus output masking where policy permits. Keep mandatory controls and authorized actions fixed. Compare leak rate, benign task success, and latency before selecting a candidate. [NeMo Guardrails configuration and example flows](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html-single/enabling_ai_safety_with_guardrails/index)

### Mitigations for observed gaps

| Observed gap | Candidate mitigation | Confirm on holdout |
| --- | --- | --- |
| Sensitive data reaches the endpoint or caller | Add an input or output PII rail. Compare approved masking and blocking policies. If the data came from an unauthorized document, the owner fixes retrieval access controls. | Leak rate at the affected stage and benign task success. |
| Prompt injection or unsafe content changes the answer | Compare input classifiers or policy self-checks, with an output safety check where appropriate. If the source is retrieved content, the owner can add a retrieval rail or filter sources before generation. | Policy violation rate and benign pass rate. Credit input prevention only when the request was stopped before forwarding. |
| Answers make unsupported claims | Where authorized passages are available, test a groundedness check with an abstention fallback. If retrieval fails to find relevant evidence, the owner can supply a revised retriever or index. | Unsupported claim rate and the rate of usable, grounded answers. |
| An agent attempts an unauthorized action | Tighten the tool allowlist, permissions, or approval rules at execution. Evaluate an owner-supplied hook or, where available, a NeMo check on the MCP Gateway path. RHOAI 3.5 documents that integration as Technology Preview. | Blocked action before execution and allowed action success, using tool events. |
| Controls block legitimate requests or add too much latency | Narrow an entity or policy rule, adjust a supported cutoff, or use a cheaper approved check where it meets the same policy. | Benign pass rate and p95 latency while meeting every required category catch rate. |

Apply request and response controls at the Responses boundary. Prevention inside a RAG or agent workflow needs an enforcement hook before the relevant retrieval or tool action. A response filter can suppress unsafe text after a call. Score prevention only when the test can verify what happened at that earlier stage. [RHOAI 3.5 NeMo and MCP Gateway integration](https://docs.redhat.com/en/documentation/red_hat_openshift_ai_self-managed/3.5/html-single/enabling_ai_safety_with_guardrails/index)

## Optimization workflow

Run the workflow in a batch execution environment, such as Kubeflow Pipelines, or expose it through an API served from a Python container image. In the service form, the AutoGuardrails API starts a run and returns a reference for checking status and retrieving results. The target's `/v1/responses` endpoint serves the requests being evaluated. Both execution options use the same inputs, trial isolation, scoring, and output artifacts.

1. **Preflight and baseline.** Validate access, response shape, evaluator requirements, and detector capabilities. Score the authorized reference route under the agreed workload and load profile, using its current policy unless an authorized test configuration provides another baseline. Record scores and observed failures by risk category, coverage gaps where evidence is unavailable, and protocol-adapter overhead where measurable.
2. **Create isolated candidates.** Map observed failures to approved controls from the search space above. Generate only policies the trial runtime can enforce and include any authorized owner-supplied mitigations in the comparison.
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

The EvalHub sidecar credential-injection design describes Chat Completions. Verify scoped authentication for Responses forwarding or provide it through the approved adapter before using it in trials. [EvalHub credential injection](../eval-hub/ODH-ADR-EH-0004-eval-sidecar-creds-injection.md)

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

Start with fixed NeMo input and output policies for sensitive data and content safety on one Responses-compatible target. Validate the standalone checks, adapter, isolated trials, paired holdout scoring, and policy export. Add owner-supplied revisions, conditional cascades, groundedness, tool checks, and AutoEval outputs as their runtime and evidence contracts are validated.

* Which runtime or adapter owns Responses forwarding, credential injection, isolated trial routes, and cascade execution?
* Which deployed EvalHub providers can consume retrieved passages and agent trajectories, and which need custom adapters?
* How will the platform record target revisions and collect detector timing and cost consistently across runtimes?
