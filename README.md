# Vector / Zenith

Vector is the platform. Zenith is the AI built on top of it.

This is my independent AI systems project. The machine running it is an ordinary laptop, so the problem is fairly practical: how much useful, verifiable work can a small local model do when the surrounding system is designed carefully?

The current baseline uses:

- Ryzen 7 4800H
- NVIDIA RTX 3050 Laptop GPU, 4 GB VRAM
- about 8 GB RAM class
- Fedora 44
- llama.cpp
- Qwen3.5-0.8B-Q4_0

The project is local-first. The main pieces are model inference, a bounded controller, policy and tool handling, retrieval, governed memory, provenance, verification, execution traces, and resource control.

## What I am testing

The central idea is simple enough to measure:

> Can a compact model do substantially more useful work on bounded technical tasks when the system around it handles retrieval, memory, tools, verification, provenance, and compute allocation well?

That is still a research question. I am not claiming that a 0.8B model is already equivalent to a frontier model.

## A look at the system

```text
user task
   |
   v
task / state contract
   |
   v
controller + difficulty / resource policy
   |
   v
policy / scope / tool broker
   |          |          |
   |          |          +--> tools / authorized execution
   |          +-------------> retrieval / memory
   +------------------------> local model
                |
                v
       evidence / provenance
                |
                v
        verifier / evaluator
          |             |
          |             +--> abstain / unknown
          v
      final response
          |
          v
   trace / benchmark ledger
```

A few rules sit underneath that diagram:

1. Model output is not evidence.
2. Retrieved text does not automatically become instruction.
3. Tool output does not automatically become truth.
4. Memory writes need provenance.
5. When a trust requirement cannot be satisfied, the system should abstain or return unknown.

## Results I am comfortable publishing

These are measurements from the archived work, with their original scope.

| Work | Result | What it shows |
|---|---:|---|
| M4 integration | 33 modules, 350 tests, 0 failures, 1 skip | Local software validation |
| Verifier v2 | 12/12 targeted tests | The patched verifier passed the targeted suite |
| Verifier v3.3 | 36/36 affected integration tests | Offline verifier audit |
| Provenance mutation testing | 3,312/3,312 rejected | The tested provenance mutations did not pass |
| Seed sweep | 100 seeds | Synthetic robustness testing across the recorded cases |
| Real-Qwen holdout | 32 tasks | Small holdout for verifier behavior |
| Historical throughput | 175.34 tok/s | Runtime throughput in one specific configuration |

The throughput number is just throughput. It is not a reasoning score.

The 32-task Qwen holdout is small and synthetic. It does not establish general security, broad factual reliability, or frontier capability.

Verifier v3.3 is an offline-reviewed cumulative patch. It is **not merged into the protected `main` branch**, so I do not describe it as the live product.

## What is still open

The big questions are still open.

- How much does the full Vector execution path improve task completion over raw Qwen?
- Where does the system actually bottleneck: retrieval, tools, memory, routing, model size, or verification?
- Can additional compute be spent selectively instead of on every task?
- What does a fair benchmark look like for verified useful work?
- Does the architecture hold up on unseen tasks?
- Is VBLC worth building after the baseline is measured?

The next phase is to make the complete path real and measure it end to end before choosing the next major intervention.

## Experiment Zero

Experiment Zero is a separate research track inside the project. It studies whether token-level state transitions in the hybrid Qwen architecture have useful low-order interaction structure under controlled deletion.

It is deliberately kept separate from the main product work.

An early result that looked like future-token influence was later explained by execution-shape mismatch and retired. That result stays in the project record because the failure is useful evidence.

See [docs/EXPERIMENT_ZERO.md](docs/EXPERIMENT_ZERO.md).

## Research discipline

I keep four claim labels:

- **Proven**: directly reproduced by a defined test, audit, or measurement.
- **Supported**: there is evidence, but the scope is limited.
- **Hypothesized**: plausible and worth testing.
- **Untested**: not evaluated yet.

Failed approaches stay documented. A later successful result does not erase the earlier failure.

## Public boundary

This repository is the public technical face of Vector / Zenith. It contains architecture notes, selected measurements, research questions, negative results, and roadmap material.

The private project contains implementation details, raw experiment bundles, internal prompts, unpublished artifacts, and other material that is not ready for release.

## Current roadmap

1. Build the full trustworthy execution path.
2. Compare raw Qwen with progressively stronger Vector orchestration.
3. Measure correctness, verified task completion, tool use, retrieval, memory, abstention, latency, throughput, and resource use.
4. Choose the first major capability intervention from a measured bottleneck.
5. Only then consider adapters, larger compact models, or VBLC.

---

Built and tested by **Shivam Prasad Raut**.

Portfolio: https://shivamraut.com.np/  
GitHub: https://github.com/ShivamDual
