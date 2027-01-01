# Latent Program Runtime

**Status:** Research architecture; not implemented  
**Priority:** P2 research track; must not block P0 local alpha  
**Last reviewed:** 1 January 2027

## 1. Purpose

Define a safe, model-neutral boundary for experimenting with latent-space programming (LSP) in creator-controlled video editing.

LSP is not another name for prompt engineering, ordinary inpainting, or a VACE call. In the approach described by the LSP project, a language model writes and revises a program that inspects and modifies a frozen generative model's intermediate representations during generation. The model weights remain fixed. Depending on the model, those representations can include encoder features, noisy latents during sampling, and transformer attention.

The runtime described here is our proposed integration architecture. It is not a claim that the LSP authors have released a reusable runtime or that any candidate model already satisfies this interface.

## 2. Product boundary

LSP is an optional refinement backend behind the existing placement pipeline:

1. The creator chooses a candidate scene and approves an exact brand asset.
2. The deterministic placement pipeline produces a baseline composite and a machine-readable diagnosis.
3. The planner may propose a bounded refinement program for a specific defect, such as a surface boundary, shadow mismatch, local exposure inconsistency, or occlusion transition.
4. A model-specific adapter executes only the operations that the loaded model explicitly supports.
5. The result is decoded and evaluated against the source, placement recipe and exact approved asset.
6. The compositor restores the exact approved brand artwork and protected source regions.
7. Final QA runs again. The creator reviews and approves the export.

LSP must never become the authority for brand artwork, product labels, legal copy, creator endorsement, or final approval.

## 3. Runtime topology

    Creator goal + approved asset
              |
    Placement recipe + deterministic baseline
              |
    QA diagnosis + allowed edit region
              |
    Latent-program planner
              |
    Typed program validator / budget checker
              |
    Model capability adapter
              |
    Frozen generative model + instrumented inference loop
              |
    Latent interventions + bounded iterations
              |
    Decode / render / trace
              |
    Independent quality evaluator
          /           \
      revise          reject
          \           /
    Exact-asset restoration + deterministic composite
              |
    Final QA + creator approval + provenance

The planner, validator, adapter, evaluator and compositor are separate components. A model adapter must not be allowed to approve its own output.

## 4. Seven skill families

The LSP project describes seven reusable skill families. They are capability labels, not guaranteed features of every generative model.

| Skill | Meaning in this product | Candidate creator-editing use |
|---|---|---|
| Feature transport | Move or copy spatial/temporal features | Keep an inserted surface or surrounding scene coherent through camera motion |
| Local denoising | Regenerate selected spatial/temporal regions while anchoring the rest | Repair a local boundary, reflection or transition without regenerating the full frame |
| Attention steering | Link selected regions to earlier or related appearances | Preserve the identity and appearance of a tracked object across frames |
| Latent refinement | Decode, measure a visible error and update selected latent positions | Reduce alignment, edge, brightness or shadow mismatch |
| Scene memory | Store and update object state when hidden or off-screen | Preserve foreground ordering and object identity through occlusion |
| Sample reuse | Align and reuse generated keyframes or spans | Reuse a clean view or aligned segment as a temporal anchor |
| Motion planning | Estimate and guide trajectories | Keep placement motion consistent with a moving camera or supported object path |

A skill is exposed only when the adapter proves the operation is technically available and passes its conformance tests. Do not emulate a missing skill by silently substituting a prompt.

## 5. Model adapter contract

Each adapter must publish a machine-readable capability manifest.

Required manifest fields:

- Model identifier, source repository, immutable revision and checkpoint hashes.
- Model code, weight and dependent-encoder licences.
- Supported inference framework and exact runtime version.
- Input modalities, frame limits, resolution limits and timebase.
- Available internal hook points and tensor metadata.
- Supported skill identifiers and operation versions.
- Whether gradients or other optimisation signals are available.
- Whether the inference loop is patchable without unsupported monkey-patching.
- Memory and compute profile measured on named hardware.
- Determinism/replay limitations, random seed behaviour and known nondeterminism.
- Data handling mode: local, remote, or hybrid.
- Explicit limitations and known failure modes.

The adapter API should be capability-driven rather than a universal lowest-common-denominator promise. An unsupported operation must fail closed with a clear error.

### 5.1 Required adapter lifecycle

1. Load model and pinned dependencies.
2. Validate checkpoint hashes and licence profile.
3. Expose immutable capability metadata.
4. Register typed hooks at named inference stages.
5. Accept a validated latent program and execution budget.
6. Capture only the state tensors declared by the capability manifest.
7. Apply permitted interventions.
8. Emit output frames, trace metadata and a replay record.
9. Release hooks and memory even when a job fails.

### 5.2 Candidate hook points

- VAE encoder feature maps.
- Noisy video latents at specified sampling steps.
- Transformer attention blocks and selected heads/tokens where exposed.
- VAE decoder output and supported gradient path.
- Keyframe or latent-span conditioning interfaces.
- External scene-memory state passed between program steps.

These are conceptual adapter hooks. Their actual availability, semantics, shape and coordinate systems must be measured for each model and version.

## 6. Typed latent-program interface

Do not execute free-form LLM-generated Python, shell commands, notebooks, arbitrary imports, filesystem access, network calls, dynamic evaluation, or model weight mutation.

The planner emits a typed declarative program. A compiler converts it to a narrow runtime instruction sequence. The initial schema should support only named operations such as:

- select_region: bind a region to a placement recipe mask or approved region annotation.
- select_time: bind a frame interval to an explicit source timebase.
- transport_features: apply a bounded transform to a declared feature tensor.
- denoise_region: request a bounded local update with an explicit anchor policy.
- link_attention: apply a bounded attention relation between approved region references.
- refine_latents: run a fixed number of error-measurement/update iterations.
- update_scene_memory: update a structured object/occlusion record.
- align_sample: align a selected keyframe or span to a declared coordinate system.
- guide_trajectory: constrain a path using a declared motion reference.
- decode_and_measure: decode and return approved QA measurements.

Every operation must declare:
- Operation and schema version.
- Model capability required.
- Source clip and source fingerprint.
- Region/mask reference and coordinate system.
- Frame interval and timebase.
- Tensor stage, layout and expected shape.
- Numeric bounds and allowed parameter range.
- Maximum iterations and compute budget.
- Anchor/protection policy.
- Expected evaluator signal.
- Whether the operation is deterministic or stochastic.

The compiler validates references, bounds, tensor metadata, operation ordering and budgets before any model hook runs.

## 7. Mandatory safety and integrity constraints

### Region and time confinement

- Every writable region must be a subset of the approved edit mask.
- Protected regions must be read-only.
- Time intervals must be explicit and within the source clip.
- Operations must reject invalid, empty, malformed or out-of-range masks.
- No operation may silently expand the edit region.

### Exact brand asset integrity

- The approved logo, package art, product label and legal text are immutable source assets.
- Generative output is never accepted as the authoritative copy of a mark or text.
- The exact approved asset is composited back from the original supplied file after refinement.
- Asset hashes and rendered overlay hashes are recorded.
- OCR and pixel/feature checks are complementary QA, not substitutes for source-asset restoration.

### Source and people protection

- Source footage is read-only.
- Faces, bodies, hands, speech, apparent actions and endorsements are protected by default.
- No operation may create a synthetic action that implies a person used, held, consumed, recommended or endorsed a product.
- The initial LSP track is limited to environmental surfaces and surrounding visual harmonisation.

### Execution isolation

- No arbitrary code execution.
- No network access from the latent program.
- No file reads/writes except through the job's declared artifact store.
- No weight updates or model training.
- Strict tensor size, frame count, iteration, wall-clock and VRAM budgets.
- Cancellation must remove hooks and release resources.
- All rejected operations produce an auditable reason.

### Approval

- LSP output is an unapproved draft.
- The evaluator cannot grant creator or brand approval.
- Any change after approval invalidates approval for the changed artifact.
- No publishing action is available to the latent runtime.

## 8. Scene memory design

Scene memory should initially live outside the model as a versioned structured record, not as hidden untraceable state.

A record may include:
- Stable object/track ID.
- Class/description and confidence.
- Last observed time and evidence-frame reference.
- Current visible/occluded/off-screen state.
- Foreground/background ordering relations.
- Geometry and coordinate-system reference.
- Appearance references selected by the tracking pipeline.
- Provenance and expiry rules.

Memory updates must cite observations or creator corrections. A generative model may consume this record as context but may not rewrite trusted annotations without an explicit review step.

## 9. Determinism and provenance

Persist:
- Latent-program source and compiled instruction hash.
- Planner model/version and prompt/template version where applicable.
- Generator model/checkpoint hash.
- Adapter source revision and hook manifest.
- Runtime and dependency lock information.
- Source, mask, scene-memory and approved asset hashes.
- Seeds, sampling parameters and compute budgets.
- Per-step intervention trace and evaluator outputs.
- Decoded preview/output hashes.
- Exact-asset restoration report.
- Human corrections, rejections and approvals.

Where exact bitwise replay is impossible, document the reason and define measurable replay tolerances.

## 10. Relationship to current architecture

- OpenCV/Blender deterministic compositing remains the default renderer.
- SAM 2.1, AllTracker, TAPIR and depth models remain upstream perception/tracking components.
- VACE/Wan2.1 remains a separate candidate masked-generation route unless a specific implementation independently exposes and passes the required latent hooks.
- LSP is a control/runtime approach, not a video model and not a synonym for VACE.
- MiniMax H3 is an initial research candidate because the LSP project demonstrates programming its representations. It is not the default, bundled, or globally deployable model.
- A second model adapter should be evaluated before treating this interface as model-neutral in practice.

## 11. Delivery gates

**Gate A: inspectability.** A candidate model exposes stable, documented state tensors and safe hook points without changing its weights.

**Gate B: one-operation proof.** One narrowly scoped intervention can be applied, decoded, measured and replayed on a fixed test clip.

**Gate C: conformance.** Mask confinement, protected-region preservation, exact asset restoration, traceability and cancellation tests pass.

**Gate D: comparative quality.** The benchmark shows a repeatable benefit over the strongest deterministic and ordinary masked-editing baselines.

**Gate E: product value.** The improvement justifies hardware, latency, support and licensing costs while reducing creator correction effort.

Until all gates pass, this runtime remains an experimental research adapter. It must not enter P0 defaults or release bundles.

## 12. Source references

- Latent Space Programming project: https://latent-space-programming.github.io/
- MiniMax H3 model card: https://huggingface.co/MiniMaxAI/MiniMax-H3
- MiniMax H3 licence: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE
- VACE upstream: https://github.com/ali-vilab/VACE
- Existing product specification: ../../PRD.md

The LSP project page reports a publication date of 29 December 2026 and says the full paper is forthcoming. Re-check the official project and paper before claiming exact reproduction or implementing paper-specific details.
