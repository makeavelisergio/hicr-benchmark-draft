# HCIR Runtime Core

**Running large language models on commodity hardware without compromise.**

HCIR (Hierarchical Context-Invariant Residency) is a mathematical framework for inference optimization. The code is straightforward — the value is in knowing **what to build and why**.

---

## Core Principles

The framework rests on a single insight:

> The boundary of a representation is not the boundary of the object.

From this, three invariants govern all physical transformations:

- **Identity:** The same logical artifact executes at every moment. ρ(P_t) = M_Q for all t.
- **Completeness:** No part of the model disappears from the physical realization.
- **Availability:** Required parts arrive in compute-accessible memory before they are needed.

These are not aspirations. They are hard constraints. Every optimization — streaming, compression, caching, scheduling — must preserve all three simultaneously.

### Demand is not Delivery

A central architectural separation:

- **Factual Demand** — what the computation requires (exists independently of how it is served)
- **Delivery Action** — the mechanism chosen to satisfy demand (may be delayed, replaced, or coalesced)
- **Predictive Prefetch** — speculative delivery before demand is established (separate system, never overrides factual demand)

Low priority may delay delivery. It **never erases demand**. This prevents the most common failure mode in streaming inference: the scheduler silently drops work it considers "not worth it."

### Contractor Algebra

Every decision passes through hard constraints first, then weighted optimization:

```
D_U^(0)  →  C₁ ∩ C₂ ∩ ... ∩ Cₙ  →  D_U*  →  argmin Score(u)
```

Identity fiber, RAM budget, timing deadlines, kernel admissibility — each is a contractor that narrows the domain of admissible actions. Only after closure does weighted ranking apply.

**Truth first. Economics second.**

---

## Results

All benchmarks: **single laptop, 16 GB RAM, CPU-only, NVMe SSD. No GPU.**

### Model Streaming — Larger Than RAM

| Model | Total Params | Active | Size | Prompt (t/s) | Gen (t/s) |
|-------|-------------|--------|------|--------------|-----------|
| Inkling 2 Mini (IQ4_NL) | 26B | ~2B | 16.4 GB | 13.73 | 4.48 |
| Qwen3.6-35B-A3B (Q4_K) | 35.5B | 3B | 20.6 GB | 36.35 | 5.94 |
| Qwen4-35B-A3B (Q4_K_XL) | 35B | 3B | 36.2 GB | 3.52 | 4.26 |

The 36.2 GB Qwen4 model runs on 16 GB RAM. It never fully fits in memory. The runtime streams expert weights from SSD on demand, maintaining exact inference semantics — not approximation.

### Custom Quantization (R4)

Same KAT-Coder 35B model (11.9 GB), same hardware, same threads:

| Build | Prompt (t/s) | Generation (t/s) |
|-------|-------------|-------------------|
| R4 custom kernel | 41.21 | **9.79** |
| Standard baseline | 43.63 | 8.52 |

**+15% generation throughput** with verified lossless repack (maxdiff=0). Baseline does not recognize the R4 format and falls back to a generic path. Gain is workload-dependent — generation-bound workloads benefit most.

### Async Expert Delivery (E1-A/B)

Models larger than RAM stream expert weights from SSD. The transport layer issues prefetch requests asynchronously, with zero-drop delivery guarantees:

| Mode | Prompt (t/s) | Generation (t/s) | mmap regions |
|------|-------------|-------------------|--------------|
| Baseline | 27.44 | 7.29 | 0 (copied to RAM) |
| **E1-A+B** | **43.57** | 7.71 | 30,720 (mmap-backed) |
| **Δ** | **+58.8%** | +5.8% | all experts mmap'd |

**E1-A:** Async transport delivers expert prefetch requests — 15,400/15,400 delivered, zero drops across 15K+ tokens.

**E1-B:** Expert tensors stay in mmap region instead of being copied to separate buffers. This eliminates duplicate memory usage and enables real SSD prefetch.

**E1-C (tested, rejected):** Region coalescing (sort + merge adjacent ranges) added CPU overhead that exceeded the I/O savings. Expert tensors are already contiguous, so there's little to coalesce. Overhead dominated gains.

**E2 (tested, findings):** Added timing instrumentation to measure overlap between prefetch and compute:
- Queue latency: avg 6ms, max 97ms (time between publish and worker pickup)
- Delivery time: ~0μs (PrefetchVirtualMemory returns immediately - it's a hint, not synchronous I/O)
- High-priority worker thread: caused priority inversion, 382 dropped demands, max latency 2.7s

**Conclusion:** PrefetchVirtualMemory provides no measurable overlap because it's fire-and-forget. The OS may load pages asynchronously, but we have no visibility into when they're actually ready. True overlap requires explicit async I/O with completion tracking (E5 in HCIR spec) or readiness-aware compute scheduling.

The prompt processing speedup comes from reduced memory pressure — mmap-backed experts don't duplicate data in RAM. Generation improves modestly because hot experts are already in page cache. Real prefetch gain appears when model exceeds RAM and experts are read from SSD on-demand.

### Runtime Configurations — Structural Analysis Modes

Same Inkling model with optional diagnostic/analysis layers active:

| Config | Prompt (t/s) | Gen (t/s) | Mode |
|--------|-------------|-----------|------|
| Baseline | 13.73 | 4.48 | production inference |
| Full stabilizer stack (v5) | 1.01 (diagnostic) | 3.39 | structural analysis across all 48 layers |
| + Phase observer (v9) | 0.72 (diagnostic) | 3.31 | structural analysis + runtime phase monitoring |

Prompt speed drops in diagnostic mode because per-layer analysis runs on every token during prefill. Generation throughput remains practical (3.3+ t/s) — the analysis runs in parallel with decode. Production mode (baseline) has no overhead.

### KV Context Compression

| Metric | Before | After | Reduction |
|--------|--------|-------|-----------|
| Context tokens | 474 | 301 | −36.5% |
| Allocated context | 5,182 MiB | 77.8 MiB | **−98.5%** |
| Available RAM | 89 MiB | 1,812 MiB | +1.68 GiB freed |
| Quality closure | stop@739 | stop@736 | equivalent |

10× more context on the same hardware. Layer-sensitive boundary conditions preserve EOS closure.

### Long-Context Focus Stability

**Test:** Qwen3.6 35B, 32K context, CPU-only. Embedded instruction at token 1, generate 2938 tokens across 6 topic sections, verify instruction recall at the end.

| Metric | Result |
|--------|--------|
| Tokens generated | 2,938 |
| Generation speed | 5.46 t/s |
| Stop type | **eos** (natural, not forced) |
| Instruction recall | **exact match** |
| Coherence | full — zero repetition, zero degradation |
| All sections completed | yes |

The model maintained focus across the entire generation. Instruction from position 1 was executed correctly at position 2938. No context dilution, no repetition loops, no premature termination.

---

## What We Sell

Not the code. The code is a fork of llama.cpp with custom kernels — any competent engineer can reproduce it.

**What is hard and valuable:**

1. **Knowing which invariants to enforce** — and why alternatives fail silently
2. **Demand/delivery separation** — the architectural decision that prevents silent work dropping
3. **Contractor ordering** — which constraints to apply first, and why truth must precede economics
4. **Layer-sensitive boundaries** — knowing that rotating late layers destroys EOS closure
5. **When NOT to optimize** — understanding that prefetch before factual pipeline is a category error

These decisions came from months of experiments, failures, and mathematical analysis. They transfer to any model architecture and any hardware configuration.

---

## Architecture

```
    Logical Artifact (M_Q)
           │
    Identity Fiber: ρ(P_t) = M_Q ∀t
           │
     ┌─────┼─────┬───────┬────────┐
     │     │     │       │        │
   RAM   SSD   Page   Expert    KV
  active  back  cache   cache   cache
```

Transport scheduling: factual demand → admissible delivery → cost ranking → execution.

---

## Reproduction

```bash
# Streaming speed
llama-bench -m <model.gguf> -t 10 -p 512 -n 128 -r 3

# Quality
llama-perplexity -m <model.gguf> -t 10 -c 512
```

---

## Contact

For licensing, consulting, or integration into your infrastructure:

**Email:** makeavelisergio@gmail.com
**GitHub:** [makeavelisergio](https://github.com/makeavelisergio)

---

*Results measured 2026-12-09. Hardware: Intel CPU, 16 GB RAM, NVMe SSD. No GPU.*
