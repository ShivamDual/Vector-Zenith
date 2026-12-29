# Vector / Zenith — Technical Brief

## What is it?

Vector / Zenith is an independent AI systems project built around a compact local language model.

The current baseline is Qwen3.5-0.8B-Q4_0 running through llama.cpp on a Ryzen 7 4800H / RTX 3050 laptop-class machine.

The surrounding system handles:

- task control
- policy and scoped tools
- retrieval
- governed memory
- provenance
- verification
- execution traces
- resource control

## Why build it this way?

A small model has obvious limits. The project asks how much of the useful work can be recovered by improving everything around the model.

The test is not whether the system sounds smarter in a demo.

The test is whether it completes more useful technical work correctly, with evidence, at a measurable compute and latency cost.

## What has actually been measured?

### Software validation

M4 local validation:

- 33 modules
- 350 tests
- 0 failures
- 1 skipped because the complete corpus was unavailable

### Verification

Verifier v2:

- 12/12 targeted tests passed
- 120 model calls across 32 real-Qwen holdout tasks
- observed wrong answers were converted to abstentions rather than silently accepted in the tested holdout

Verifier v3.3 offline audit:

- 36/36 affected integration tests passed
- 3,312/3,312 tested deterministic provenance mutations rejected
- 100-seed sweep across the archived lookup, memory, multi-document, long-context, and adversarial/stale cases

### Runtime

Historical local throughput:

**175.34 tok/s**

That is a runtime measurement in one configuration. It is not a reasoning or capability score.

## What failed?

The verifier initially accepted some adversarial answers because its matching logic was too loose.

Tightening the matcher exposed a different problem: forged evidence could still pass if it matched the expected relation exactly.

That led to explicit provenance binding against canonical source material.

Experiment Zero also produced an early result that looked like future-token influence. After matching the execution shapes, the interpretation did not survive. The claim was retired.

Those failures are part of the project record.

## What is still unknown?

The project has not yet established:

- broad capability parity with large hosted models
- general security
- sustained 80+ tok/s together with high reasoning quality
- generalization to unseen tasks
- useful VBLC learning gains
- a broad capability gain from routing alone

## The next experiment

The next benchmark compares:

**A. raw model**

**B. model + retrieval / tools**

**C. full Vector orchestration**

using the same base model and controlled task set.

Primary metrics:

- task correctness
- verified task completion
- useful abstention
- tool success
- retrieval quality
- latency
- tokens generated
- RAM / VRAM
- failure mode

The goal is to measure how much verified useful work the surrounding system adds over the same model.

## Public/private boundary

This repository contains the public architecture, evidence scope, research notes, and roadmap.

The private implementation and raw experiment bundles remain separate.

The public project intentionally does not claim more than the evidence supports.
