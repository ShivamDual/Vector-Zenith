# Evidence

This page records what the project has actually measured.

## M4 integration

The final local validation reported:

- 33 modules
- 350 tests
- 0 failures
- 1 skipped

The skipped case depended on the complete knowledge corpus, which was unavailable in that environment.

## Verifier v2

The fresh targeted suite passed 12/12 tests.

A real-Qwen holdout used 120 model calls across 32 tasks. In that holdout, the adaptive verifier turned observed wrong answers into abstentions rather than silently accepting them.

That is evidence about the tested behavior. It is not a general security result.

## Verifier v3.3

The offline audit reported:

- 36/36 affected integration tests passed
- 3,312/3,312 deterministic provenance mutations were rejected
- 100 seeds completed across lookup, memory, multi-document, long-context, and adversarial/stale cases
- the cumulative patch was replayed from the archived pristine M4 source and passed the listed patch, compile, focused-test, red-team, fuzz, and seed-sweep gates

The strongest result is the repeated testing of the trust boundary against forged, stale, and mutated provenance.

Verifier v3.3 is not merged into protected `main`.

## Throughput

A historical local run recorded:

**175.34 tok/s**

This is useful runtime evidence for that configuration. It does not say anything by itself about reasoning quality.

## What remains unproven

The project has not established:

- broad capability parity with frontier models
- sustained 80+ tok/s together with high reasoning quality
- general security
- generalized routing gains
- useful VBLC learning gains
- broad Experiment Zero generalization

Those remain open experiments.
