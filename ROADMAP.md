# Roadmap

## 1. Make the full execution path real

The target path is:

```text
model
 -> controller
 -> policy / scope
 -> retrieval / tools
 -> governed memory
 -> provenance-aware verifier
 -> trace
 -> final response
```

The end-to-end path needs to preserve provenance, fail closed when required evidence is missing or invalid, and remain replayable.

## 2. Establish a capability baseline

Compare raw Qwen against the same model wrapped with progressively stronger Vector components.

Measure:

- correctness
- verified task completion
- tool-use success
- retrieval quality
- memory correctness
- abstention quality
- time to first token
- throughput
- RAM / VRAM
- resource and thermal behavior

The main metric is not raw tokens per second. It is how much verified useful work the system gets done for the time and hardware it consumes.

## 3. Find the first real bottleneck

Only after the baseline is measured should the next intervention be chosen.

Candidates include:

- retrieval
- tool use
- routing
- memory
- a larger compact model
- adapters
- VBLC
- another mechanism revealed by the benchmark

## 4. VBLC

VBLC means Vector Burst Learning Capsule.

The planned workflow is:

manifest -> lineage -> evaluator -> candidate checkpoint -> holdout -> promotion or rejection

No automatic weight changes from arbitrary chat or retrieved documents.
