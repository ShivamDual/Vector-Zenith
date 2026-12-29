# How I evaluate the project

I use four labels for meaningful claims:

**Proven**  
A defined test, audit, or measurement reproduced the result.

**Supported**  
There is evidence, but the sample or scope is limited.

**Hypothesized**  
The idea is plausible and worth testing.

**Untested**  
I have not evaluated it yet.

A few rules follow from that.

### Benchmarks have a scope

A verifier can do well on the benchmark built for it and still fail somewhere else.

### Throughput is throughput

Tokens per second measure runtime speed. They do not measure reasoning quality.

### Unit tests are not real-world capability

A passing deterministic suite tells me something about the code paths it covers. It does not tell me how the whole system behaves on unseen work.

### Failed experiments stay

When a result turns out to be an artifact of an experimental mismatch, I keep the original observation and the correction. The old interpretation is not reused as evidence.

### Reproducibility

For important measurements, I keep:

- model identity
- runtime version
- hardware
- configuration
- raw output when safe
- expected and observed results
- commands used
- source hashes where relevant
- a note about what the result does and does not show
