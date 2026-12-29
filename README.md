# Vector / Zenith

Vector is the platform. Zenith is the AI built on top of it.

I started this as a personal AI systems project on my own laptop. The useful constraint is also the annoying one: I do not have a pile of GPUs sitting around. The system has to make a small local model do more useful work without hiding the hard parts.

Current baseline:

- Ryzen 7 4800H
- NVIDIA RTX 3050 Laptop GPU, 4 GB VRAM
- about 8 GB RAM class
- Fedora 44
- llama.cpp
- Qwen3.5-0.8B-Q4_0

The project is local-first. Around the model I am building a controller, policy and tool layer, retrieval, governed memory, provenance, verification, execution traces, and resource controls.

## The question

I am testing whether a compact model becomes substantially more useful on bounded technical work when the surrounding system handles things like retrieval, memory, tools, verification, provenance, and compute allocation well.

I do not treat that as a solved problem. A 0.8B model is not being presented here as a frontier-model equivalent.

## The current path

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

Some rules are non-negotiable:

1. Model output is not evidence.
2. Retrieved text does not automatically become instruction.
3. Tool output does not automatically become truth.
4. Memory writes need provenance.
5. If a required trust check cannot be satisfied, the system should abstain or return unknown.

## What I have measured

These numbers come from archived work and keep their original scope.

| Work | Result | Scope |
|---|---:|---|
| M4 integration | 33 modules, 350 tests, 0 failures, 1 skip | Local software validation |
| Verifier v2 | 12/12 targeted tests | Targeted verifier tests |
| Verifier v3.3 | 36/36 affected integration tests | Offline verifier audit |
| Provenance mutation testing | 3,312/3,312 rejected | Tested deterministic mutations |
| Seed sweep | 100 seeds | Recorded synthetic cases |
| Real-Qwen holdout | 32 tasks | Small verifier holdout |
| Historical throughput | 175.34 tok/s | One runtime configuration |

The throughput number is just a throughput number. It does not measure reasoning quality.

The real-Qwen holdout is small and synthetic. It does not establish general security, broad factual reliability, or frontier capability.

Verifier v3.3 is an offline-reviewed cumulative patch. It is **not merged into the protected `main` branch**, so I do not describe it as the live product.

## What broke

Some of the most useful results came from things going wrong.

The first verifier accepted adversarial answers because its matching rules were too loose. A later version still allowed forged-but-exact evidence because the evidence itself was not tied back to a canonical source.

That pushed the design toward explicit provenance binding.

Experiment Zero had another useful failure. An early result looked like future-token influence. Once the execution shapes were matched, that interpretation did not hold up. I retired the claim instead of keeping it around because it sounded interesting.

Those failures stay in the project history.

## What is still open

The next useful questions are:

- How much does the complete Vector path improve task completion over raw Qwen?
- Where is the first real bottleneck: retrieval, tools, memory, routing, model size, or verification?
- Can extra compute be spent only when it helps?
- What benchmark actually measures verified useful work rather than just speed?
- Does the architecture hold up on tasks it has not seen before?
- Is VBLC worth building after the baseline is measured?

I want those answers from controlled tests, not from screenshots or a nicer demo.

## Experiment Zero

Experiment Zero is a separate research track. It looks at token-level state transitions in the hybrid Qwen architecture under controlled deletion and asks whether low-order interaction structure can support state repair.

It is not being used as evidence that the main Vector system is capable.

See [docs/EXPERIMENT_ZERO.md](docs/EXPERIMENT_ZERO.md).

## How I label results

- **Proven** means a defined test, audit, or measurement reproduced the result.
- **Supported** means there is evidence, but the scope is limited.
- **Hypothesized** means the idea is plausible and still needs testing.
- **Untested** means I have not evaluated it yet.

I keep failed experiments instead of rewriting the history after a successful result.

## Public boundary

This repository is the public technical face of Vector / Zenith.

It contains architecture notes, selected measurements, research questions, failed approaches, and roadmap material.

The private project contains implementation details, raw experiment bundles, internal prompts, unpublished artifacts, and other material that is not ready for release.

## Roadmap

1. Make the complete trustworthy execution path real.
2. Compare raw Qwen with progressively stronger Vector orchestration.
3. Measure correctness, verified task completion, tool use, retrieval, memory, abstention, latency, throughput, and resource use.
4. Pick the next intervention from a measured bottleneck.
5. Only then consider adapters, another compact model, or VBLC.

---

Built and tested by **Shivam Prasad Raut**.

Portfolio: https://shivamraut.com.np/  
GitHub: https://github.com/ShivamDual
