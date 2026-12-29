# Vector benchmark specification

## Purpose

Measure the incremental value of the Vector system around the same base model.

The central comparison is:

> How much verified useful work does Vector add over raw Qwen, and what does that improvement cost?

## Conditions

### A — Raw model

Qwen3.5-0.8B-Q4_0 with the fixed baseline inference configuration.

No Vector retrieval, memory, controller, or verifier.

### B — Retrieval / tools

Same model and inference configuration.

Adds only the minimum retrieval and tool layer needed for each task.

### C — Full Vector

Same model and inference configuration.

Adds the current controller, retrieval, governed memory, scoped tools, provenance, verifier, and trace path.

The exact components included in each condition must be recorded before the run.

## Task set

Use a fixed evaluation set that is not changed after looking at the results.

Suggested categories:

1. direct technical questions
2. multi-step reasoning
3. retrieval from supplied documents
4. structured extraction
5. tool-use tasks
6. code/debugging tasks
7. tasks where the correct answer is "unknown"
8. tasks with conflicting or stale evidence

Start small enough to inspect every failure manually.

A first release can use 8-12 tasks per category.

## Controls

Keep constant:

- model file and hash
- llama.cpp version
- hardware
- context settings
- temperature and sampling settings
- task wording
- retrieved source set where applicable
- timeout rules
- maximum output length
- tool availability

Do not compare different model sizes in the first benchmark.

## Primary metrics

### Correctness

Was the final answer correct according to a fixed reference or expert-reviewed rubric?

### Verified task completion

Was the correct answer produced and accepted by the trust/verification path?

### Useful abstention

When the evidence is missing, stale, conflicting, or insufficient, did the system abstain rather than guess?

### Tool success

Did the selected tool execute correctly and did its result support the final answer?

### Retrieval quality

When retrieval is needed, did the system surface the right evidence?

### Latency

Record:

- time to first token
- total task latency

### Throughput

Record generated tokens per second.

Report this separately from correctness.

### Resource use

Record peak and steady-state:

- VRAM
- RAM
- CPU utilization where practical

## Secondary analysis

For every failed task, classify the first major failure as:

- model knowledge
- reasoning
- retrieval
- tool selection
- tool execution
- memory
- provenance
- verifier
- orchestration
- timeout / resource

A benchmark without failure analysis will not tell us what to improve.

## Statistical discipline

Do not choose the benchmark after seeing the results.

For repeated stochastic runs:

- fix the task set
- record seeds
- report mean and spread
- retain raw per-task results
- do not hide failed runs
- distinguish deterministic failures from stochastic failures

For deterministic or near-deterministic tasks, one run may be enough for the first baseline, but important results should still be replayable.

## What would count as a useful result?

A useful result is not "Vector won."

A useful result would look more like:

> On the fixed task set, Vector increased verified task completion by X percentage points, reduced unsupported answers by Y points, and added Z seconds of median latency while using W additional memory.

The benchmark should make that statement possible.

## Anti-cheating rules

- no task selection after the run
- no manual editing of generated answers before scoring
- no changing the verifier after seeing the result
- no deleting bad trials
- no moving difficult tasks into an "out of scope" set after failure
- keep the exact benchmark version with the results

## Public reporting

When the first benchmark is complete, publish:

1. task-set description
2. model and runtime versions
3. hardware
4. exact condition definitions
5. aggregate results
6. per-category results
7. failure taxonomy
8. raw result file where safe
9. limitations

A benchmark result should be reproducible before it is used as a headline claim.
