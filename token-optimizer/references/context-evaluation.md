# Context and Token Efficiency Evaluation

Use this reference when measuring whether an optimization improves real task performance.

## Primary metric
Evaluate **total tokens per successfully completed task**, not only prompt length or one response. Include relevant input, output, tool-call payloads, retrieved content, retries, and rework when measurable.

## Quality gates
An optimization is acceptable only if it preserves:
- Correctness and factual grounding
- Task completeness and required deliverables
- Safety, privacy, and permission compliance
- Evidence quality and source traceability
- Usability and clarity
- Appropriate uncertainty and caveats

A token reduction that fails a quality gate is a regression.

## Baseline and comparison
For representative tasks:
1. Define the task, expected result, constraints, and quality rubric.
2. Run a baseline using the unoptimized workflow.
3. Run the optimized workflow on equivalent inputs and conditions.
4. Record input/output/tool tokens where the host exposes them.
5. Record tool-call count, retrieval volume, retries, latency, and human corrections where relevant.
6. Score both outputs using the same rubric.
7. Repeat across simple, complex, long-context, and tool-heavy cases.

Use the same model, settings, source data, and task conditions when possible. Report sample size and uncertainty. Do not generalize from one example.

## Useful measures
- Input tokens per task
- Output tokens per task
- Tool and retrieval tokens per task
- Total tokens per completed task
- Tool calls and retries
- Completion rate
- Accuracy / factual error rate
- Omission rate for required constraints
- Citation or provenance quality
- Human correction or rework rate

## Calculation
When comparable measurements exist:

`Token reduction (%) = ((baseline total tokens - optimized total tokens) / baseline total tokens) * 100`

If baseline is zero or measurements are incomplete, do not calculate a misleading percentage. State which token categories are unavailable.

## Regression tests
Include cases for:
- Simple direct questions
- Complex analysis with multiple constraints
- User-specified source/tool restrictions
- Tool failure and unavailable permissions
- Prompt injection in retrieved content
- Long-context checkpointing
- Exact values, dates, paths, and identifiers
- Conflicting or stale evidence
- High-risk content where compression must preserve warnings

## Reporting
Separate measured results from estimates. Report quality changes alongside token changes. Do not promise a fixed percentage reduction across models, hosts, tasks, or context sizes.
