# Vector benchmark report

Status: template. No final capability result has been claimed yet.

## Question

How much verified useful work does Vector add around the same compact model, and what does that improvement cost?

## Experimental conditions

| Condition | Model | Retrieval | Tools | Memory | Verifier | Controller |
|---|---|---|---|---|---|---|
| A: Raw |  | no | no | no | no | no |
| B: Assisted |  |  |  | no | no | limited |
| C: Vector |  |  |  |  |  |  |

Fill this table before running the benchmark.

## Environment

- hardware:
- OS:
- model file:
- model hash:
- llama.cpp version:
- configuration:
- context length:
- sampling:
- task-set version:

## Task distribution

| Category | Tasks | A | B | C |
|---|---:|---:|---:|---:|
| Direct technical |  |  |  |  |
| Multi-step reasoning |  |  |  |  |
| Retrieval |  |  |  |  |
| Structured extraction |  |  |  |  |
| Tool use |  |  |  |  |
| Code/debugging |  |  |  |  |
| Unknown / insufficient evidence |  |  |  |  |
| Conflicting / stale evidence |  |  |  |  |

## Primary metrics

- correctness
- verified task completion
- useful abstention
- tool success
- retrieval quality
- time to first token
- total task latency
- generated tokens/sec
- peak VRAM
- peak RAM

## Failure taxonomy

For each failed task, label the first major failure:

- model
- reasoning
- retrieval
- tool selection
- tool execution
- memory
- provenance
- verifier
- orchestration
- resource / timeout

## Result summary

### Aggregate

| Metric | Raw | Assisted | Vector |
|---|---:|---:|---:|
| Correctness |  |  |  |
| Verified completion |  |  |  |
| Useful abstention |  |  |  |
| Tool success |  |  |  |
| Median latency |  |  |  |
| tok/s |  |  |  |
| Peak VRAM |  |  |  |
| Peak RAM |  |  |  |

### Failure analysis

Write the first-order failure distribution and include examples.

## Interpretation

Answer:

1. What did Vector improve?
2. What did it not improve?
3. What did it make worse?
4. Which component appears responsible?
5. What should be tested next?

## Claim boundary

Do not write "Vector is smarter" unless a specific, reproducible metric supports a narrowly defined claim.

Do not use throughput as a proxy for intelligence.

Do not hide failed tasks or change the benchmark after observing the results.

## Reproducibility

Record:

- exact task-set version
- exact model hash
- runtime version
- hardware
- commands
- environment
- raw per-task output
- scoring rules
- verifier version
- random seeds where applicable
