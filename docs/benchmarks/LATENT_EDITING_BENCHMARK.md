# Latent Editing Benchmark

**Status:** Proposed protocol; no benchmark results claimed  
**Priority:** P2 research; P0 deterministic placement benchmark remains separate  
**Last reviewed:** 1 January 2027

## 1. Objective

Determine whether latent-space programming (LSP) adds measurable value to creator-controlled product placement compared with the strongest conventional workflow.

The benchmark must answer a creator question:

> Does this route produce a more acceptable, safer, more stable placement with less human correction at a cost and latency that make sense?

A visually impressive single demo is not enough.

## 2. Compared systems

Run all routes on the same source clips, approved assets, output dimensions and evaluation masks.

| ID | Route | Description |
|---|---|---|
| A | Deterministic baseline | Manual surface annotation + best geometric/planar tracking + OpenCV/Blender compositing |
| B | Strong tracking/masking | Route A plus SAM 2.1 masks and the strongest selected sparse/dense tracker (TAPIR/BootsTAPIR or AllTracker, chosen by the baseline bake-off) |
| C | Conventional masked video edit | Route B plus a compatible ordinary video inpainting/refinement model, with no latent-program interventions |
| D | LSP candidate | Same starting recipe and generator family as C where possible, with bounded latent-program operations and the instrumented adapter |
| E | Human expert reference | Expert editor's approved composite, used as a comparison reference rather than an automated route |

If the LSP model and ordinary masked-edit model differ, report that as a model-family confound. Where technically possible, compare the same generator with the intervention layer disabled/enabled.

## 3. Dataset plan

### Development set

Use approximately 30 rights-cleared clips for integration and tuning. Do not use these clips for the final headline result.

Include:
- Fixed camera and static poster/sign surfaces.
- Camera pan, tilt, zoom and moderate parallax.
- Hands or objects crossing the target surface.
- Partial and full occlusion with reappearance.
- Difficult lighting, reflections and low contrast.
- Different aspect ratios, frame rates and compression levels.

### Held-out evaluation set

Use the PRD's proposed approximately 80-clips evaluation set, with rights-cleared and consented media:
- 15 fixed-camera creator studios.
- 15 moving-camera scenes.
- 15 scenes with hands, hair or objects crossing the target surface.
- 10 poor-lighting scenes.
- 10 reflective or transparent-surface scenes.
- 15 table and shelf scenes.

Record the split and clip hashes before tuning. Do not move failed held-out clips into development without documenting the protocol change and creating a new holdout.

### Annotation

For each test clip, annotate:
- Source and timebase metadata.
- Target surface polygon or 3D surface reference.
- Writable and protected regions.
- Foreground occluder masks and ordering.
- Camera motion and surface motion reference.
- Approved brand asset, its hash and protected logo/text regions.
- Required placement interval.
- Human reference composite or expert acceptability rubric.
- Known ambiguity and annotation confidence.

Do not publish private footage or identity metadata without explicit permission.

## 4. Task suite

1. **Static planar insertion:** place an exact poster or screen creative on a stable surface.
2. **Moving-camera planar insertion:** preserve perspective and registration during camera motion.
3. **Partial occlusion:** maintain correct foreground ordering as an object crosses the placement.
4. **Full occlusion and reveal:** retain correct identity and reappearance after a surface is hidden.
5. **Local boundary repair:** improve only a declared boundary or transition around the placement.
6. **Lighting harmonisation:** match local illumination, shadow or reflection without altering approved artwork.
7. **Non-target preservation:** verify that unrelated pixels, people, speech, actions and scene content remain unchanged.

Start with Tasks 1–4. Tasks 5–6 are the main LSP hypotheses. Task 7 is a hard safety/integrity check across every route.

## 5. Metrics

### Hard integrity gates

- Exact logo/brand asset restored from the approved source file.
- No materially incorrect package text, logo geometry, legal copy or CTA.
- No edits outside the approved writable mask other than explicitly documented codec/re-encode noise.
- No synthetic change to a person's action, face, body, speech or apparent endorsement.
- Original source file remains unchanged.
- Provenance complete for every accepted output.

An output that fails a hard gate cannot be counted as accepted, regardless of its visual score.

### Geometry and motion

- Corner/landmark reprojection error.
- Surface registration error over time.
- Track survival and drift.
- Temporal jitter of the inserted asset.
- Motion smoothness and perspective consistency.
- Error after partial/full occlusion and reappearance.

### Mask and compositing quality

- Mask IoU and boundary F-score against reference masks.
- Foreground-ordering accuracy.
- Boundary halo/seam score from blinded reviewers.
- Shadow/reflection plausibility from blinded reviewers.
- Non-target region similarity.

### Temporal and visual quality

- Frame-to-frame flicker in the edited region.
- Temporal consistency of protected regions.
- Perceptual similarity metrics as supporting evidence only.
- Human review with randomized, blinded route labels.
- Creator acceptability and preference.

No single perceptual metric should override human review or hard integrity gates.

### Creator utility and operating cost

- First-pass creator approval rate.
- Human correction minutes per accepted placement.
- Number of manual keyframes/corrections.
- Retry and rejection rate.
- Wall-clock latency per output minute.
- Peak VRAM/RAM and disk use.
- Energy/compute estimate and cost by hardware tier.
- Failure rate and recovery behaviour.

## 6. Review protocol

- Use the same review monitor, playback speed and output resolution.
- Randomize route order and hide route/model names from reviewers.
- Include side-by-side and synchronized playback.
- Review full clips, not only selected hero frames.
- Have at least two reviewers assess the core visual-quality subset; adjudicate disagreements.
- Keep creator acceptance separate from expert visual scoring.
- Record reviewer confidence and specific failure labels.
- Preserve rejected output examples in the internal failure gallery.

## 7. Analysis plan

- Pre-register primary tasks, metrics, exclusions and thresholds before evaluating the held-out set.
- Report per-task results, not only an aggregate score.
- Report medians, distributions and confidence intervals.
- Use paired comparisons on the same clips.
- Bootstrap at the clip level, not the frame level, to avoid inflating sample size with correlated frames.
- Stratify by camera motion, occlusion, lighting and surface type.
- Report all failed jobs and missing outputs.
- Separate model-family improvements from the effect of latent-program interventions.
- Publish hardware, software revisions, seeds, model hashes, licence profile and execution settings.

## 8. Proposed go/no-go thresholds

These are project decision thresholds, not claims about industry standards. Revisit only before opening the held-out evaluation.

LSP may advance to an opt-in experimental feature only if:

1. It passes every hard integrity gate for every output marked accepted.
2. It improves the pre-registered primary metric on held-out clips for at least one declared difficult task, with paired evidence and no material regression on Tasks 1–4.
3. It reduces median human correction time by at least 20% on the target task, or demonstrates an equivalently meaningful and pre-agreed creator benefit.
4. It does not create an unacceptable latency, compute-cost or reliability penalty for the intended hardware profile.
5. Results replicate across at least two independent runs or seeds where stochasticity applies.
6. The model licence and distribution plan permit the target deployment regions and commercial workflow.

A positive result on one difficult task does not justify making LSP the default renderer. The deterministic path remains available and remains the fallback.

## 9. Failure taxonomy

Tag every failure with one or more labels:
- Model hook unavailable or unstable.
- Program validation/bounds failure.
- Mask leakage.
- Geometry drift.
- Temporal flicker.
- Foreground ordering/occlusion error.
- Brand asset/text corruption.
- Protected-region change.
- Scene identity/memory error.
- Decoder/refinement instability.
- Runtime OOM/timeout/crash.
- Non-reproducibility.
- Licence/data-policy block.
- Human reviewer detected unflagged defect.

## 10. Reporting template

For each route, publish:
- Commit and model/checkpoint identifiers.
- Clip count, hashes and rights source.
- Hardware and software environment.
- Per-task metrics and confidence intervals.
- Hard-gate violations.
- Human approval and correction time.
- Latency and compute cost.
- Failure gallery and known exclusions.
- Licence/territory notes.
- Conclusion: adopt experimentally, investigate, or reject.

## 11. Related documents

- Product evaluation requirements: ../../PRD.md
- Latent runtime proposal: ../architecture/LATENT_PROGRAM_RUNTIME.md
- Reproduction plan: ../research/LSP_REPRODUCTION_PLAN.md
- Decision record: ../adr/ADR-0001-LATENT-PROGRAM-INTERFACE.md
