# ADR-0001: Treat Latent-Space Programming as a Gated Model-Adapter Research Track

**Status:** Proposed  
**Date:** 1 January 2027  
**Decision owners:** Project maintainers  
**Decision scope:** Architecture direction, not an implementation approval

## Context

Open Creator Monetisation already proposes a pipeline based on scene understanding, surface detection, segmentation, tracking, geometry, deterministic compositing, QA and optional masked generative refinement.

That architecture does not yet implement or define latent-space programming.

The LSP project describes a different control approach: a language model writes and revises programs that inspect and modify a frozen generative model's intermediate representations, including encoder features, noisy latents and attention patterns. Its public page demonstrates seven skill families and uses MiniMax H3 in its video examples. The page is dated 29 December 2026 and states that the full paper is forthcoming.

The idea is relevant to hard placement tasks such as local boundary repair, motion-aware feature transport, lighting transitions and object continuity through occlusion. It also introduces risk: model-specific hooks, high inference cost, latent-state instability, difficult reproducibility, new security boundaries and licensing constraints.

MiniMax H3 is a useful first research candidate but not a globally neutral dependency. Its published Community License Agreement excludes the EU, UK, Republic of Korea and USA from the default Applicable Territory and includes additional downstream and commercial requirements.

## Decision

1. **Do not add LSP to the P0 core path.** P0 remains local-first discovery, conventional masks/tracking, deterministic compositing, QA, approval and export.
2. **Create a separate latent-program runtime interface.** The interface is capability-driven and model-adapted; it must not assume every model exposes the same internals.
3. **Use a typed declarative program, not arbitrary LLM-generated code.** The initial operation allowlist is small, bounded by explicit regions, time ranges, model capabilities and compute budgets.
4. **Keep the generator frozen.** This project will not update or fine-tune model weights as part of latent-program execution.
5. **Preserve deterministic compositing as the final authority.** Exact approved brand artwork must be restored from source assets after refinement.
6. **Keep VACE/Wan2.1 separate.** It is an optional masked-generation route, not an LSP implementation unless a specific version independently demonstrates the required hooks and passes the adapter conformance suite.
7. **Evaluate MiniMax H3 as a research candidate only.** Do not bundle weights, make it a default, or expose it in excluded territories without separate authorization and legal review.
8. **Require a controlled benchmark before product adoption.** The benchmark must compare deterministic, conventional masked-editing and LSP routes on identical clips and assets.
9. **Require creator review.** Neither the planner nor evaluator can approve or publish an output.

## Consequences

### Positive

- The project can investigate direct latent control without coupling the core renderer to one model.
- The architecture can support future models when they expose usable internal hooks.
- Explicit safety boundaries reduce the risk of arbitrary generated code and unintended scene changes.
- The benchmark creates a measurable adoption decision rather than relying on attractive demonstrations.
- Deterministic workflows remain usable if LSP is unavailable, too costly or not beneficial.

### Negative and trade-offs

- The adapter and typed program runtime add research and maintenance work.
- Model internals can change between releases, requiring version-pinned adapters and conformance tests.
- Latent manipulation may require substantial GPU memory and can remain difficult to reproduce.
- H3's licence makes it unsuitable as a global default under the reviewed terms.
- Some refinements may be achievable more cheaply with conventional masks, tracking and compositing.

## Alternatives considered

### A. Treat VACE as LSP

Rejected. Masked video generation and latent-space programming are not the same capability. VACE may be a useful generator in its own right, but no LSP-compatible hooks are assumed.

### B. Run LLM-generated Python directly against model internals

Rejected. It creates an unrestricted execution surface, makes safety validation difficult and undermines reproducibility. Use a typed, narrow program schema.

### C. Make MiniMax H3 the default backend

Rejected. The model is large, the required hook feasibility has not been proven, and the published licence has territorial and commercial restrictions incompatible with a globally uniform default.

### D. Ignore LSP and continue with deterministic compositing only

Deferred rather than rejected. Deterministic compositing remains the P0 product path. A focused research test is justified only for difficult cases where conventional techniques have measurable limitations.

## Revisit conditions

Revisit this decision when one or more of the following occurs:
- The full LSP paper and reproducible implementation details are released.
- A candidate model exposes stable, maintainable latent/attention hooks.
- An alternative model has compatible global commercial terms.
- The held-out benchmark shows a repeatable improvement in creator acceptance or correction time without violating integrity gates.
- Runtime cost and hardware requirements become compatible with the creator audience.

## References

- LSP project: https://latent-space-programming.github.io/
- MiniMax H3 model card: https://huggingface.co/MiniMaxAI/MiniMax-H3
- MiniMax H3 licence: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE
- Latent runtime proposal: ../architecture/LATENT_PROGRAM_RUNTIME.md
- Reproduction plan: ../research/LSP_REPRODUCTION_PLAN.md
- Benchmark protocol: ../benchmarks/LATENT_EDITING_BENCHMARK.md
