# LSP Reproduction and Feasibility Plan

**Status:** Research plan; no LSP implementation claimed  
**Priority:** P2; must not block P0  
**Last reviewed:** 1 January 2027

## 1. Research question

Can a typed, bounded latent-program runtime improve creator-controlled product placement in existing footage beyond the best deterministic and ordinary masked-generation workflow, while preserving exact brand assets, protected source regions, creator control and practical operating cost?

This is narrower than reproducing every LSP demonstration. The project should validate the smallest useful skill set for monetisation editing before investing in a general-purpose latent-program system.

## 2. Evidence baseline and confidence

The official LSP project page is the primary source:

https://latent-space-programming.github.io/

As reviewed on 1 January 2027, the page:
- Lists a publication date of 29 December 2026.
- Says the full paper is "to be released soon".
- Describes an LLM writing, executing, inspecting and revising programs over a frozen generative model's internal states.
- Shows interventions at encoder features, noisy latents during sampling and transformer attention.
- Describes seven skill families: feature transport, local denoising, attention steering, latent refinement, scene memory, sample reuse and motion planning.
- Demonstrates the approach using MiniMax H3 and reports author-presented results on selected physics and video-editing benchmarks.
- Explicitly shows a limitation where a human reviewer notices an error missed by the LLM.

These are project-author descriptions and demonstrations, not an independent replication or evidence that the same gains transfer to product-placement footage. The exact paper, code, prompts, evaluation protocol and checkpoint revisions must be inspected when publicly available.

Do not copy reported LSP benchmark scores into product claims. Re-run the relevant baselines and tasks.

## 3. Why it may matter here

Conventional compositing is strong when geometry, tracking and occlusion are sufficiently observable. It can struggle with local visual integration such as:
- A replacement surface whose surroundings need context-aware repair.
- A boundary that changes under motion or partial occlusion.
- A shadow/reflection transition that is difficult to reproduce procedurally.
- A moving object or camera where temporal consistency needs a stronger learned prior.

LSP may provide a programmable way to guide a generative model at intermediate representations rather than relying only on a text prompt or a broad inpainting mask.

However, LSP may add high compute cost, implementation fragility, model-specific coupling and new failure modes. It earns a place only when it improves the accepted creator outcome, not because latent manipulation is novel.

## 4. Model candidate: MiniMax H3

The official model card is here:

https://huggingface.co/MiniMaxAI/MiniMax-H3

The model card describes a 33B-parameter dense single-stream Omni Transformer, a Qwen3-VL-32B-based encoder, visual and audio VAE components, and open checkpoint files. Its published visual VAE uses 16x spatial and 4x temporal compression with 24 latent channels. The LSP project itself presents H3-based demonstrations.

Why it is the first feasibility candidate:
- It is the model used in the LSP project's public demonstrations.
- The published model architecture includes the kinds of encoder, latent and transformer components relevant to the proposed research.
- Its published checkpoints make local inspection possible in principle.

What remains unproven:
- Whether the current released inference implementation exposes stable intervention hooks at the required stages.
- Whether attention tensors can be intercepted and modified with manageable memory cost.
- Whether gradients or local latent optimisation are available and practical in the chosen runtime.
- Whether useful scene memory can be incorporated without relying on unpublished hosted components.
- Whether the LSP paper's exact implementation and prompts will be released.
- Whether any of the seven skills produce a measurable advantage on creator placement footage.

The H3 model card describes H3-Context-IR as a hosted preprocessing/orchestration system not included in the open-source release. It also describes a separate high-resolution regeneration component. Do not assume these hosted pieces are available locally or necessary for the minimum experiment.

### 4.1 H3 licensing is a gating issue

H3 is not Apache or MIT. The published MiniMax H3 Community License Agreement defines an Applicable Territory that excludes the European Union, United Kingdom, Republic of Korea and United States. It also includes redistribution, downstream terms, safeguards, attribution, commercial revenue and other use restrictions. Commercial products/services over USD 20 million in annual revenue require prior written authorization under the published agreement. The agreement also restricts use of H3 outputs or results to improve other AI models.

Official licence: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE

Consequences for this project:
- Do not bundle H3 weights or make H3 a default dependency.
- Do not claim that an open-source distribution makes H3 globally usable.
- Any H3 experiment must check the user's and service's applicable territory and the current licence.
- Do not expose the H3 workflow in excluded territories without separate authorization and a legal review of the safeguards required.
- Preserve the H3 licence and required notices if distribution is ever contemplated.
- Do not use H3 outputs to train or improve another AI model.
- Re-check the exact current agreement before each public or commercial release.

India is not named among the listed excluded territories in the reviewed agreement, but this does not remove the other contractual requirements or make the model suitable as a global default.

A different model with commercially compatible terms and adequate hook access should be preferred for a globally distributed product, even if H3 is useful as a research reference.

## 5. Research phases

### Phase 0: Source and licence audit

1. Revisit the official LSP page and check whether the full paper, code, supplementary material or benchmark data have been released.
2. Record publication metadata, authors, paper version, code licence and dataset licences.
3. Read the exact LSP method and identify which operations depend on model-specific implementation details.
4. Snapshot the MiniMax H3 model card, source revision, model files and current licence.
5. Write a release-territory and data-flow note before downloading or executing model weights.

**Exit:** an evidence ledger with source URLs, revisions, rights, unresolved questions and a reproducible environment manifest.

### Phase 1: Model internals feasibility

1. Download only the minimum permitted H3 files into a local research workspace after licence review.
2. Inspect the inference graph and locate the visual encoder, VAE, transformer and denoising loop.
3. Add read-only probes first. Record tensor names, shapes, dtype, device, stage, coordinate conventions and memory use.
4. Determine whether the inference framework supports hook registration/removal without monkey-patching brittle internals.
5. Capture a short baseline generation with all probes disabled.
6. Verify the probe-only path does not change output beyond the measured nondeterminism envelope.
7. Attempt one controlled intervention on a synthetic test pattern, not creator footage.

**Exit:** at least one stable, documented state can be read and safely modified, with hooks cleaned up on failure.

### Phase 2: Minimum skill proof

Prioritise only the skills with direct placement value:

1. Local denoising in a tightly bounded region.
2. Latent refinement using a measurable decoded alignment/edge/brightness error.
3. Feature transport for a simple surface/camera-motion test.
4. Attention steering only if the model exposes a stable, interpretable hook and the first three do not solve the task.

Treat scene memory initially as an external structured record. Test sample reuse and motion planning only after a placement use case justifies them.

**Exit:** a single fixed clip and fixed asset show an intervention that can be repeated and independently evaluated against a no-intervention control.

### Phase 3: Safe runtime prototype

Implement the typed interface in docs/architecture/LATENT_PROGRAM_RUNTIME.md. Build:
- A capability manifest.
- A typed program schema and validator.
- A compiler for a tiny allowlist of operations.
- Region/time/memory/iteration budgets.
- Hook lifecycle tests and failure cleanup.
- Per-step traces and content hashes.
- Exact approved asset restoration.
- An evaluator outside the model adapter.

Do not permit arbitrary Python or shell execution from the planner.

**Exit:** security, confinement, trace and cancellation tests pass before a creator-facing UI is considered.

### Phase 4: Benchmark and go/no-go

Run the benchmark in docs/benchmarks/LATENT_EDITING_BENCHMARK.md against:
- Deterministic OpenCV/Blender compositing.
- The strongest available tracking/masking baseline.
- Ordinary masked video editing without latent-program interventions.
- The LSP-enabled adapter.

Use identical source clips, assets, resolutions, masks and review protocol. Record failures and resource use, not only best examples.

**Exit:** LSP improves an agreed creator-facing metric on held-out clips without violating any integrity hard gate.

## 6. What not to do

- Do not treat VACE as an LSP implementation.
- Do not assume any diffusion or flow model is programmable merely because it has latents.
- Do not assume a public weight file implies accessible or stable internal hooks.
- Do not implement arbitrary generated Python as the latent-program language.
- Do not allow generation to redraw logos, product labels, legal copy or creator identity.
- Do not move LSP into the P0 application path before it passes the benchmark.
- Do not tune and report on the same clips as if they were held out.
- Do not present author-reported LSP metrics as this project's results.

## 7. Deliverables

- Source/evidence ledger and licence report.
- H3 and alternate-model capability matrix.
- Read-only hook-inspection prototype.
- One-operation latent intervention notebook or isolated research script.
- Typed runtime prototype and conformance tests.
- Benchmark dataset manifest and rights record.
- Baseline and LSP comparison report with failure gallery.
- ADR update recommending adopt, defer or reject.

## 8. Go/no-go criteria

Proceed beyond research only when all are true:
- Stable internal hook points are accessible under a maintainable adapter.
- A typed, restricted execution interface is practical.
- Exact brand art and protected source regions remain intact.
- The held-out benchmark shows a repeatable improvement over the best non-LSP baseline.
- Human correction time or creator acceptance improves enough to justify compute and support cost.
- Model terms permit the intended geographic, commercial and data workflow.
- Human review catches the errors that automated QA misses.

Otherwise retain deterministic compositing and conventional masked refinement as the product path. A well-documented no-go is a successful research result.

## 9. Source links

- LSP project and method overview: https://latent-space-programming.github.io/
- MiniMax H3 model card: https://huggingface.co/MiniMaxAI/MiniMax-H3
- MiniMax H3 licence: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE
- Current product requirements: ../../PRD.md
- Runtime proposal: ../architecture/LATENT_PROGRAM_RUNTIME.md
- Benchmark protocol: ../benchmarks/LATENT_EDITING_BENCHMARK.md
