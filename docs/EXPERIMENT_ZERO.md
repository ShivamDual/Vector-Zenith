# Experiment Zero

Experiment Zero is a separate research track inside Vector / Zenith.

## Question

The work asks whether token-level neural state transitions in the hybrid Qwen architecture have predictable low-order interaction structure under controlled deletion, and whether that structure could support state repair for unseen deletion combinations without full replay.

## Established observations

- matched-shape prefix controls were stable
- an earlier apparent future-token influence signal was retired after execution-shape mismatch analysis
- source review identified the relevant hybrid recurrent-state operator and the interaction between attention KV state and recurrent state serialization
- full per-sequence memory checkpoint restore was bit-identical for the tested continuation
- state-size scaling was measured in the archived experiments

## Still unresolved

- the exact semantics of compacted deletion interventions
- whether recurrent-state restoration alone is enough for deletion repair
- interaction-order generalization to unseen deletion combinations
- storage and performance break-even
- novelty relative to prior work

## A useful boundary

Experiment Zero is not being used as proof of Vector product capability.

The project also does not call affine recurrence composition novel.
