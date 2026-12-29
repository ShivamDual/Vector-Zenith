# Architecture

## Names

**Vector** is the platform layer.

**Zenith** is the AI/entity built on it.

**VBLC** means Vector Burst Learning Capsule, the planned controlled learning and checkpoint workflow.

## Main path

```text
                 +-----------------------+
                 |       User task       |
                 +-----------+-----------+
                             |
                             v
                 +-----------------------+
                 | Task / state contract |
                 +-----------+-----------+
                             |
                             v
                 +-----------------------+
                 | Bounded controller    |
                 | difficulty / resource |
                 +-----------+-----------+
                             |
                             v
                 +-----------------------+
                 | Policy / scope /      |
                 | tool broker           |
                 +-----+-------+---------+
                       |       |
              +--------+       +---------+
              |                            |
              v                            v
      +---------------+            +--------------+
      | Model provider|            | Retrieval /  |
      | llama.cpp     |            | memory/tools |
      +-------+-------+            +------+-------+
              |                           |
              +-------------+-------------+
                            |
                            v
                  +----------------------+
                  | Evidence / provenance|
                  +----------+-----------+
                             |
                             v
                  +----------------------+
                  | Verifier / evaluator |
                  +----------+-----------+
                             |
                  +----------+----------+
                  |                     |
                  v                     v
             response             abstain / unknown
```

## Trust rules

1. Model output is not evidence.
2. Retrieved text is not automatically instruction.
3. Tool output is not automatically truth.
4. Memory writes require governed provenance.
5. Source-backed claims need provenance checks.
6. Missing, malformed, stale, or conflicting provenance should fail closed.
7. Authorization sits outside the language model.
8. Important state should remain inspectable and auditable.

## Separate stores

The intended design keeps separate stores for:

- task state
- continuity memory
- knowledge and evidence
- procedural skills
- inference caches

That separation matters because durable memory should not be an accidental by-product of retrieval or model output.

## Resource model

The project is designed for laptop-class hardware. The system therefore treats memory, VRAM, latency, thermal behavior, and throughput as engineering constraints.

Raw tokens per second are one measurement. The broader goal is useful, verified work per unit of compute.
