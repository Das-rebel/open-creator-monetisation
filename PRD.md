# Product Requirements Document

**Product:** Open Creator Monetisation  
**Repository:** Das-rebel/open-creator-monetisation  
**Status:** Proposed; product definition and technical validation  
**Version:** 0.2  
**Last updated:** 1 January 2027  
**Intended first-party code licence:** Apache License 2.0

## 1. Summary

Open Creator Monetisation is an open-source, local-first application and processing toolkit that helps creators monetise existing video libraries.

It scans creator-authorised video files, indexes scenes and candidate surfaces, ranks monetisation opportunities, prepares sponsor segments or visual placements, creates reproducible edits, performs automated quality checks, and supports creator-controlled publishing workflows.

The product supports two separate output classes:

1. **Platform-native dynamic sponsorship assets:** separate sponsor segments and supporting metadata prepared for a platform's authorised native workflow. The platform controls attachment, playback, eligibility and reporting.
2. **Enhanced video exports:** new video masters with approved visual or editorial changes. These are new assets and do not silently replace existing uploads.

The initial release should focus on archive discovery, sponsor segment preparation, planar product placement, deterministic compositing, creator review and export. It should not depend on a marketplace or a central hosted service.

## 2. Goals

### 2.1 Primary goals

- Enable a creator to scan and index an authorised archive.
- Discover scenes that may support brand-safe monetisation.
- Let creators bring their own sponsor, affiliate product, merchandise or service.
- Prepare separate sponsor segments for supported platform-native workflows.
- Place approved artwork into suitable surfaces in creator-controlled exports.
- Preserve original media and make every edit inspectable and reproducible.
- Provide creator approval, brand approval where required, disclosure and provenance records.
- Run locally by default, with optional hosted compute.
- Support multiple models and inference providers through replaceable adapters.
- Publish the application and core interfaces as open source.

### 2.2 Secondary goals

- Support batch archive workflows.
- Provide campaign-level reporting and delivery evidence.
- Integrate with editing applications and creator-owned players.
- Support multiple languages, initially with a focus on multilingual creator archives.
- Create a public benchmark for placement quality and operating cost.

## 3. Non-goals

The initial product will not:

- Silently alter, replace or rewrite an existing platform upload.
- Promise that a creator can attach a segment to an existing video on every platform.
- Scrape or download arbitrary videos from platform URLs.
- Bypass platform eligibility, monetisation rules, paid-promotion rules or access controls.
- Publish without explicit creator action.
- Generate or clone a creator's voice, face, personality or endorsement.
- Create synthetic footage of a person using or recommending a product in the initial release.
- Train models on creator footage by default.
- Build a proprietary video foundation model.
- Require a central sponsor marketplace.
- Guarantee sales attribution or a particular revenue outcome.
- Bundle third-party model weights or datasets before their specific terms are checked.

## 4. Personas

### P1. Independent creator

Needs to unlock value from an archive without learning professional compositing software. Often has limited GPU hardware, a small budget and no dedicated sponsorship team.

### P2. Creator/editor team

Manages multiple channels and needs batch scanning, repeatable templates, review history, sponsor exclusions and predictable exports.

### P3. Brand or agency operator

Provides brand assets, campaign rules, placement requirements, prohibited categories, approvals and reporting needs. Does not control the creator's channel or final creator approval.

### P4. Developer or integrator

Builds model adapters, editing integrations, platform adapters, player integrations or alternate interfaces using documented schemas.

## 5. Core user journeys

### Journey A: Find opportunities in an old archive

1. Creator installs the desktop application or CLI.
2. Creator selects local folders containing authorised masters.
3. Application probes media metadata and creates a non-destructive working index.
4. Creator chooses archive scan settings and model profile.
5. System detects shots, transcribes audio where enabled, and samples representative frames.
6. Scene-understanding models tag context and propose candidate surfaces.
7. Ranking engine scores candidate slots and explains the main reasons.
8. Creator filters by video, format, language, surface, visibility duration and estimated correction effort.
9. Creator opens a candidate and confirms or rejects it.
10. Confirmed opportunity is saved as a placement candidate.

**Outcome:** a searchable archive opportunity catalogue, with no video modified.

### Journey B: Create a visual placement

1. Creator opens an approved opportunity.
2. Creator imports a brand-approved image, label, poster, screen creative or 3D asset.
3. Creator confirms campaign category, time window, disclosure requirements and brand restrictions.
4. System proposes surface geometry, masks and tracking.
5. Creator corrects the selected surface and keyframes as necessary.
6. System creates a placement recipe.
7. Deterministic renderer produces a low-resolution preview.
8. Automated QA evaluates tracking, flicker, occlusion, logo integrity and export consistency.
9. Optional AI refinement may be offered only when deterministic compositing fails a defined quality check.
10. Exact approved artwork is restored as a final render layer after any generative refinement.
11. Creator reviews the result and requests changes or approves.
12. Brand reviewer approves where the campaign requires it.
13. System exports a new master and provenance report.
14. Creator decides where and how to publish it.

**Outcome:** a new video asset. The application must clearly warn that it is not an in-place update to an existing platform upload.

### Journey C: Prepare a platform-native sponsor segment

1. Creator chooses a previously published video from their own records or enters a URL for reference.
2. Application explains that it cannot modify the original platform playback.
3. Creator confirms that their platform account supports the relevant feature.
4. Creator supplies or records the sponsor segment. The initial product may assemble only creator-provided footage, approved artwork, captions and disclosures.
5. System checks duration, aspect ratio, audio, file format, sponsor asset integrity and disclosure checklist.
6. Creator reviews and exports a separate segment file.
7. For the YouTube pilot, the application may upload the segment as a separate unlisted video using authorised API scopes, subject to current platform policy and quota review.
8. Creator completes the platform-controlled association step in the platform's own UI.
9. Application records the creator-confirmed association and relevant reporting metadata where available.

**Outcome:** platform-native sponsorship only where the platform enables it for that creator. The product must not represent manual Studio guidance as an API integration.

### Journey D: Repeat across an archive

1. Creator approves a brand asset and campaign rules.
2. System finds candidate opportunities across selected videos.
3. Creator selects multiple candidates.
4. System generates draft placements using reusable settings where geometry permits.
5. Every candidate receives independent QA and creator review.
6. Creator approves or rejects each output.
7. System generates a campaign export manifest and delivery report.

**Outcome:** repeatable operations without blanket auto-approval.

## 6. Product scope and priorities

Priority definitions:
- **P0:** required for a credible first public release.
- **P1:** next expansion after P0 quality and usability are established.
- **P2:** research or later product expansion.

### P0: Creator-controlled archive and placement workflow

| Capability | Requirements | Priority |
|---|---|---|
| Local media ingestion | Select folders, probe metadata, detect unsupported files, hash inputs, never overwrite originals | P0 |
| Archive index | Search by video, scene, time range, tags, language and surface type | P0 |
| Shot detection | Detect cuts and scene boundaries; allow manual correction | P0 |
| Scene understanding | Suggest scene context and candidate surfaces with confidence and evidence frames | P0 |
| Opportunity ranking | Explain why a candidate is ranked and estimate correction complexity | P0 |
| Brand asset library | Import artwork and campaign rules; store hashes and versions | P0 |
| Placement editor | Select surface, edit corners, keyframes, mask and timeline window | P0 |
| Planar tracking | Track flat surfaces through supported camera motion | P0 |
| Occlusion handling | Preserve foreground objects using masks and manual corrections | P0 |
| Deterministic compositing | Perspective, colour, grain, opacity, shadows and source preservation | P0 |
| Preview and QA | Low-resolution preview, quality report, before/after comparison | P0 |
| Approval flow | Creator approval, optional brand approval, version history | P0 |
| Export | New master, preserved original audio where possible, codec/profile settings | P0 |
| Provenance | Recipe, source hash, asset hash, model versions, settings and approvals | P0 |
| CLI | Scan archive, create reports and run supported rendering jobs | P0 |
| Model registry | Discover compatible models and display code/weight licences and resource needs | P0 |
| Documentation | Installation, privacy, rights, model setup and troubleshooting | P0 |

### P0: Sponsor segment preparation

- Import creator-recorded sponsor footage.
- Import approved brand artwork and disclosure text.
- Assemble basic segment timeline with creator-provided footage, title cards, captions and end cards.
- Preserve the creator's original recorded audio.
- Do not synthesize a creator's speech or claim they endorse a product.
- Validate configured duration and output profile.
- Export as a separate media file.
- Provide a platform-specific checklist that can be updated without changing the media engine.

### P1: Ecosystem and efficiency

- Batch archive processing and resumable job queue.
- 3D static product insertion for table and shelf surfaces.
- OpenTimelineIO project/timeline interchange.
- Editing application handoff adapters.
- Creator-owned web player with consented dynamic asset delivery.
- YouTube Analytics reporting for authorised accounts.
- Improved multilingual transcript and contextual review.
- Optional hosted GPU worker.
- Campaign report and creator/brand collaboration.
- Plugin interface for alternative scene, tracking, segmentation and rendering providers.

### P2: Advanced research

- Complex non-planar geometry.
- Reflections and transparent surfaces.
- Dynamic product interaction with people.
- Advanced relighting and generative refinement.
- Cross-creator sponsor discovery marketplace.
- Performance ranking trained on explicitly consented campaign outcomes.

P2 work must not delay a stable P0 workflow.

## 7. Detailed functional requirements

### FR-01: Local media ingestion

- Accept common video formats supported by the selected FFmpeg build.
- Probe duration, dimensions, frame rate, pixel format, audio tracks and variable-frame-rate status.
- Compute a stable source fingerprint.
- Maintain a read-only original path; all processing occurs in a working area.
- Detect duplicate files by hash.
- Allow creator to exclude files and folders.
- Record ingest errors without deleting or modifying media.
- Provide storage and expected processing estimates.

### FR-02: Archive index

- Store video, shot, scene, transcript and opportunity records.
- Support search and filters.
- Link every suggestion to exact time ranges and evidence frames.
- Permit manual tags and corrections.
- Support re-indexing without destroying creator annotations.

### FR-03: Opportunity discovery

A candidate should include:
- Video and source fingerprint.
- Start/end timestamps.
- Candidate surface type.
- Evidence frame references.
- Detection confidence.
- Estimated visible area and duration.
- Camera motion estimate.
- Occlusion complexity estimate.
- Context and category suitability flags.
- Rights/sponsor conflict status where known.
- Estimated processing tier.
- Ranking explanation.

A model-generated suitability label is a recommendation, not a legal clearance or brand-safety guarantee.

### FR-04: Placement editor

- Display source video, candidate surface, artwork and time range.
- Support surface corner adjustment.
- Support manual keyframes.
- Support masks and foreground occluders.
- Display tracked points and confidence.
- Allow freeze, undo, redo, reset and version compare.
- Show the original and composite synchronously.
- Keep all UI actions non-destructive.
- Save the recipe independently from rendered output.

### FR-05: Rendering

- Deterministic rendering is the default.
- Support planar transforms and perspective mapping.
- Support alpha, colour adjustment, grain, shadows and feathering.
- Preserve source audio and timing by default.
- Preserve exact approved artwork in a final overlay layer.
- Avoid re-encoding when a lossless or stream-copy operation is possible and technically valid.
- Expose render settings and output profile.
- Make rendering repeatable from a saved recipe and pinned dependency/model versions.

### FR-06: Generative refinement

- Disabled by default.
- Only invoke for a specified masked region and identified failure reason.
- Do not send an entire source video to a cloud provider when a selected crop or frame sequence is sufficient.
- Record provider, model, version, parameters, region and output hashes.
- Restore exact logo and text artwork afterward.
- Reject outputs that fail logo integrity, frame consistency or occlusion checks.
- Never treat generated pixels as verified source facts.

### FR-07: Sponsor segment builder

- Use creator-provided footage, audio and text.
- Support approved brand artwork, captions, disclosures and CTA cards.
- Provide editable timeline and preview.
- Preserve creator identity and recorded message.
- Do not perform voice cloning, impersonation or synthetic testimonial generation.
- Export separately from the original long-form video.
- Store the platform checklist version used for validation.

### FR-08: Approval and publishing controls

- Creator approval is mandatory before export is marked publish-ready.
- Brand approval is mandatory only where campaign terms require it.
- Approval is tied to exact asset, recipe and rendered file hashes.
- Any material edit invalidates previous approval.
- The system never publishes automatically in P0.
- Platform-native association is recorded only after creator confirmation or an authorised integration response.
- Provide takedown and revocation records where practical.

### FR-09: Provenance and audit

For each job, persist:
- Source video hash and metadata.
- Approved brand asset hash and version.
- Placement recipe version.
- Model code repository, model identifier, weight version and checksum.
- Dependency versions.
- Render settings.
- QA results and warnings.
- Creator and brand approvals.
- Export hash and technical metadata.
- Platform/distribution actions and timestamps, where known.

### FR-10: Privacy and deletion

- Local storage by default.
- No raw footage upload unless the creator explicitly chooses a remote provider or shared workflow.
- No training on creator files without separate explicit opt-in.
- Do not send media to telemetry.
- Provide per-job storage controls and deletion.
- Document which local caches, previews and logs are removed.
- Store OAuth tokens in the operating system's secure credential store.
- Never write tokens into project files, logs or model manifests.

## 8. Architecture

The application is divided into independent layers.

### 8.1 Applications

- Desktop: Tauri + React, subject to a small technical prototype and platform support tests.
- CLI: batch scanning, indexing and render commands.
- Local API: Python/FastAPI service for media jobs and model workers.
- Optional web interface: later, for self-hosted collaboration rather than a mandatory cloud product.

### 8.2 Core packages

- media-core: probing, timestamps, frame extraction and source hashes.
- scene-index: shots, scenes, transcript and evidence frames.
- scene-understanding: VLM and detector adapters.
- opportunity-ranking: explainable candidate ranking.
- placement-schema: versioned, portable placement recipes.
- geometry-engine: homography, camera transforms and keyframes.
- mask-engine: segmentation, occlusion and manual corrections.
- tracking-engine: dense, sparse and geometric trackers.
- render-engine: deterministic compositing and optional 3D.
- quality-engine: temporal, geometric, logo and media checks.
- approval-ledger: creator/brand sign-off and audit.
- model-registry: capabilities, hardware, versions and licensing metadata.
- platform-adapters: explicit capability interfaces for each platform.
- reporting: delivery and measurement exports.

### 8.3 Processing pipeline

1. Ingest and fingerprint.
2. Probe and normalise a working copy.
3. Detect shots and sample keyframes.
4. Transcribe audio if enabled.
5. Understand scenes and propose surfaces.
6. Rank opportunities.
7. Creator selects a candidate.
8. Detect and correct masks.
9. Track geometry and motion.
10. Render deterministic preview.
11. Run QA.
12. Optionally refine a masked region with a compatible generative model.
13. Restore exact brand assets.
14. Run final QA.
15. Obtain creator and required brand approval.
16. Export and record provenance.

### 8.4 Placement recipe

The recipe must be versioned and portable. It should define:
- Source fingerprint and media timebase.
- Frame-coordinate conventions.
- Surface type and corner/keyframe coordinates.
- Tracking provider and result references.
- Mask/occluder references.
- Brand asset identifier and content hash.
- Rendering and colour settings.
- Optional refinement operation and parameters.
- Approval state and recipe version.

Use rational frame time or explicit stream timebase. Avoid treating floating-point seconds as the sole timing authority.

### 8.5 Data storage

P0 can use SQLite for local metadata and a filesystem/object directory for media, masks, previews and outputs.

Use:
- Stable IDs for creator, video, scene, opportunity, asset, placement, job and approval.
- Content hashes for source and output integrity.
- Schema migrations.
- Job state transitions and recoverable task checkpoints.
- Explicit retention and deletion policies.

Do not introduce a distributed database or microservice fleet before real workloads require them.

## 9. Model and repository strategy

The system must use adapters, not hardcoded model imports. The choices below are candidates for the initial bake-off, not frozen dependencies or blanket licence clearance.

| Task | Candidate | Proposed role | Release notes |
|---|---|---|---|
| Video/scene understanding | Qwen3-VL | Understand scene, context and candidate surface semantics | Verify exact checkpoint licence, VRAM and commercial terms at release |
| Open-vocabulary detection | Grounding DINO | Propose posters, monitors, screens, shelves and other objects | Verify repository/checkpoint terms and dependency tree |
| Video segmentation | SAM 2.1 | Masks and temporal propagation | Apache 2.0 stated by upstream; pin exact release and checkpoint |
| Optional segmentation comparison | SAM 3 | Evaluate newer segmentation performance | Separate licence and access review; not in default bundle unless cleared |
| Dense tracking | AllTracker | Dense correspondence and long-range tracking candidate | Upstream repository MIT; verify checkpoint and GPU requirements |
| Sparse point tracking | TAPIR / BootsTAPIR | Track surface corners and landmarks | Upstream TAPNet repository states Apache 2.0 for code and listed checkpoints |
| Tracking comparison | Track-On family | Evaluate online memory and refinement approaches | Benchmark and verify exact repo/model licence before adoption |
| Depth | Video Depth Anything Small | Temporal depth candidate for occlusion reasoning | Small is Apache 2.0; Base/Large are CC BY-NC-4.0 per upstream |
| Geometry | OpenCV | Optical flow, homography, transforms and image processing | Pin version and review bundled codecs/build |
| 3D reconstruction | COLMAP | Advanced moving-camera geometry only | Use only when a planar approach is insufficient |
| OCR | PaddleOCR | Text/label detection and validation | Upstream code Apache 2.0; verify selected recognition model terms |
| Speech-to-text | Whisper | Transcript and time-aligned context | Upstream code MIT; check deployment/runtime requirements |
| Shot detection | PySceneDetect | Shot boundaries | BSD-3-Clause upstream |
| Generative refinement | VACE with Wan2.1 variants | Optional masked-region refinement | Upstream lists Wan2.1-VACE 1.3B and 14B as Apache 2.0; verify inherited model terms and exact checkpoint |
| Rendering | OpenCV + Blender | Deterministic 2D and optional 3D rendering | Blender is GPL; invoke as a separate process and obtain legal review of distribution/integration design |
| Media processing | FFmpeg | Probe, decode, encode, audio preservation | Build configuration affects LGPL/GPL obligations; pin and audit build |
| Timeline interchange | OpenTimelineIO | Interchange with editing tools | Apache 2.0 upstream |
| Desktop shell | Tauri | Desktop application | Review exact dependencies and platform-specific packaging |
| API | FastAPI | Local service | Review dependency licences and versions |

### 9.1 Default policy

- Use Qwen3-VL as a semantic understanding candidate, not as the tracker or compositor.
- Use Grounding DINO to propose objects, then require geometric confirmation.
- Use SAM 2.1 as the first segmentation baseline.
- Benchmark AllTracker against TAPIR/BootsTAPIR and an OpenCV geometric baseline.
- Evaluate Track-On as a challenger, not a default.
- Evaluate Video Depth Anything Small and Depth Anything 3 Small before choosing a depth default.
- Use PaddleOCR and Whisper for text and context support.
- Use deterministic OpenCV/Blender rendering before VACE.
- Keep SAM 3, VACE and larger models optional where hardware or licence constraints require it.
- Provide a CPU-capable path for ingestion, scene sampling, manual planar editing and basic compositing. Heavy AI inference may be optional.

### 9.2 Licence gate

A model is not approved merely because its GitHub repository says Apache, MIT or BSD.

For each release, verify:
1. Code repository licence.
2. Exact model weight/checkpoint licence.
3. Model card and use restrictions.
4. Dataset restrictions where redistribution or training is involved.
5. Dependency licences.
6. Commercial use and output terms.
7. Weight redistribution rights.
8. Required attribution/notices.
9. Hardware and installation conditions.

Maintain a machine-readable manifest and human-readable third-party notice. Block incompatible weights from the default installation.

### 9.3 Candidate source repositories

- Qwen3-VL: https://github.com/QwenLM/Qwen3-VL
- Grounding DINO: https://github.com/IDEA-Research/GroundingDINO
- SAM 2: https://github.com/facebookresearch/sam2
- SAM 3: https://github.com/facebookresearch/sam3
- AllTracker: https://github.com/aharley/alltracker
- TAPNet / TAPIR / BootsTAPIR: https://github.com/google-deepmind/tapnet
- Video Depth Anything: https://github.com/DepthAnything/Video-Depth-Anything
- Depth Anything 3: https://github.com/ByteDance-Seed/Depth-Anything-3
- PaddleOCR: https://github.com/PaddlePaddle/PaddleOCR
- Whisper: https://github.com/openai/whisper
- VACE: https://github.com/ali-vilab/VACE
- OpenCV: https://github.com/opencv/opencv
- COLMAP: https://github.com/colmap/colmap
- PySceneDetect: https://github.com/Breakthrough/PySceneDetect
- FFmpeg: https://github.com/FFmpeg/FFmpeg
- OpenTimelineIO: https://github.com/AcademySoftwareFoundation/OpenTimelineIO
- Tauri: https://github.com/tauri-apps/tauri

Repository and model terms can change. Check the upstream release and checkpoint page when pinning a version.

## 10. Platform integration requirements

### 10.1 Capability-based adapters

A platform adapter must declare capabilities rather than assume all platforms support the same operations.

Possible capabilities:
- Upload a new video asset.
- Upload a separate sponsor segment.
- Update metadata.
- Retrieve analytics.
- Attach a segment to an existing upload.
- Target geography.
- Retrieve segment-level reporting.
- Confirm creator eligibility.

Each capability must be independently marked as:
- Supported by official API.
- Supported only through official creator UI.
- Invite-only / account-gated.
- Not supported.
- Unknown; requires validation.

### 10.2 YouTube first adapter

The first YouTube workflow is an assisted preparation and reporting flow, not an assumed API for attaching segments.

Current official Help documentation for the Dynamic Brand Segments pilot states that participating creators must be in the YouTube Partner Program and invited to the pilot. It specifies a separate creator-led segment of 30 seconds to 3 minutes, set to unlisted with monetisation off, and a long-form target video of at least 8 minutes with monetisation and mid-roll ads enabled. The feature can apply to previously published videos. These requirements may change and must be checked at implementation time.

Official documentation: https://support.google.com/youtube/answer/17415761

P0:
- Validate segment file properties.
- Help creator assemble and export the separate segment.
- Display the current platform requirements with a checked-on date.
- Provide a link to the platform's own UI.
- Require creator confirmation of association.
- Store the original video reference and separate segment export.
- Do not claim the product attached the segment unless an authorised, documented capability confirms it.

Potential later API work:
- OAuth only for minimum required scopes.
- Upload segment as a separate video only where API policies and access permit.
- Read permitted channel/video analytics.
- Do not infer or promise an API for attaching the segment to the original upload.

### 10.3 Enhanced export integrations

The generic export workflow creates a new media file. The application must:
- Explain that it is a new asset.
- Preserve original audio unless the creator changes it.
- Provide file metadata and checksum.
- Export a disclosure checklist.
- Support manual upload and, later, authorised APIs.
- Never imply that old views, comments, URLs or monetisation carry over.

## 11. Rights, safety and compliance

This section is a product requirements checklist, not legal advice.

### Creator rights

- Require creator confirmation that they own or are authorised to process footage and audio.
- Capture music and third-party content declarations.
- Flag identifiable people and possible endorsement implications.
- Provide takedown and dispute workflow.
- Do not infer that possession of a downloaded video means the creator owns its rights.

### Brand rights

- Require brand asset uploader to confirm authority to use supplied marks and artwork.
- Record asset version and hash.
- Preserve legal text and exact logos.
- Require brand responsibility for product claims and substantiation.
- Apply campaign category exclusions.

### Disclosure

- Make paid-promotion and digitally altered/added-content checks configurable by destination and jurisdiction.
- Keep current policy URLs and last-reviewed date.
- Provide visible disclosure copy for creator review.
- Do not promise that a particular label satisfies every law or platform policy.
- Get specific legal review before launch in each target market.

### High-risk categories

The initial default policy should block or require special review for:
- Alcohol and tobacco.
- Gambling.
- Financial products and lending.
- Healthcare and medicines.
- Political or issue advertising.
- Children's content and audiences.
- Products or claims with mandatory legal disclosures.
- Products that conflict with existing sponsor agreements.

The project should default to excluding children-directed content from the first public monetisation workflow.

### AI integrity

- No voice cloning or synthetic endorsement.
- No generated logos, package text or legal disclaimers.
- No fake viewer testimony.
- No generation that changes a person's apparent actions to imply product use.
- Keep a provenance record of generative operations.
- Require final human review.

## 12. Quality requirements and evaluation

The first evaluation is a controlled benchmark, not an assertion that the product has achieved production quality.

### 12.1 Initial evaluation set

Create an opt-in, rights-cleared set of approximately 80 short clips:
- 15 fixed-camera creator studios.
- 15 moving-camera scenes.
- 15 scenes with hands, hair or objects crossing the target surface.
- 10 poor-lighting scenes.
- 10 reflective or transparent-surface scenes.
- 15 table and shelf scenes.

Capture language, lighting, camera motion, surface types, resolution, frame rate and rights metadata. Keep creator identity and sensitive metadata out of public releases unless explicitly approved.

### 12.2 Bake-off routes

A. Grounding DINO + manual surface choice + OpenCV planar tracking + deterministic compositor.

B. A + SAM 2.1 masks and TAPIR/BootsTAPIR sparse tracking.

C. A + SAM 2.1 + AllTracker dense tracking.

D. A + Track-On candidate.

E. Candidate route with Video Depth Anything Small or DA3 Small for occlusion.

F. Best deterministic route + optional VACE 1.3B refinement.

G. Hosted commercial video editing provider, only where terms allow the intended commercial use and creator media handling.

Compare on the same clips, asset artwork, output resolutions and acceptance checklist. Track model versions and hardware.

### 12.3 Metrics

**Detection**
- Candidate-surface precision and recall.
- Percentage of candidates creators accept.
- False opportunity rate by surface type.

**Geometry and tracking**
- Corner reprojection error.
- Track survival over time.
- Drift under camera motion.
- Recovery after partial occlusion.
- Processing time and peak memory.

**Masks and occlusion**
- Mask IoU against labelled frames.
- Boundary quality.
- Foreground-ordering error.
- Temporal mask consistency.

**Visual integrity**
- Exact logo/artwork fidelity.
- OCR text mismatch.
- Flicker and temporal consistency.
- Sliding and perspective mismatch.
- Human spot-test and creator acceptance.

**Operating efficiency**
- Human correction minutes per placement.
- First-pass approval rate.
- Rejection and retry rate.
- Render time per video minute.
- Peak VRAM/RAM.
- Estimated cost by hardware tier.

### 12.4 Proposed release gates

These are initial project targets to validate, not industry standards:
- At least 80% first-pass creator approval on the controlled simple planar test set.
- No accepted output with materially altered logos or legal text.
- No visible sliding or flicker in accepted outputs under the defined review protocol.
- Median human correction time below 10 minutes for simple planar placements.
- Reproducible result from a saved recipe and pinned software/model versions.
- Original source file is unchanged.
- Creator approval is recorded before an export becomes publish-ready.
- All rights, disclosure and model licence checks required for the workflow are complete.

Publish benchmark methods, hardware, failures and uncertainty. Do not publish private creator footage without explicit permission.

## 13. Non-functional requirements

### Privacy and security
- Local-first by default.
- Explicit confirmation before remote inference or upload.
- No sensitive content in analytics.
- OAuth tokens stored in OS credential storage.
- Per-job access controls for shared workflows.
- Signed or checksummed model downloads.
- Secure temporary file handling.
- Deletion controls and documented retention.

### Reliability
- Jobs resume after interruption.
- No source file is modified in place.
- Model failure does not corrupt the project.
- Rendering is atomic: incomplete outputs are not marked complete.
- Logs identify job and model versions but exclude secrets.

### Performance
- Report performance per hardware tier, resolution and model.
- Support a no-heavy-model path.
- Process selected clips and keyframes rather than every full-resolution frame during discovery.
- Allow users to cap GPU memory, disk use and remote compute spending.
- Avoid promising a fixed processing speed before benchmark evidence exists.

### Accessibility and usability
- Keyboard-operable core editor controls.
- Clear distinction between suggestion, preview, approved export and published asset.
- Confidence and uncertainty shown in plain language.
- Accessible contrast and readable timeline controls.
- Localised UI can be added without changing core schemas.

### Portability
- Open media formats and documented schemas.
- Exportable project and recipe data.
- No proprietary cloud dependency for core editing.
- Stable CLI for automation.

## 14. Analytics and success metrics

Collect only data needed for user-facing product function and only with appropriate consent.

Primary product metrics:
- Time from import to completed archive index.
- Useful candidates per hour of archive.
- Candidate acceptance rate.
- Correction time per placement.
- First-pass QA and creator approval rates.
- Jobs completed without remote processing.
- Export success rate.
- Repeated archive use.

Monetisation metrics, where a creator connects data:
- New sponsor segments prepared.
- Enhanced exports created and published.
- Creator-reported campaign revenue.
- Views or impressions reported by the destination platform.
- Link/code activity where tracking is configured.
- Brand recall survey with sample size and limitations.
- Repeat campaign intent and reorders.

Do not claim attribution without an appropriate experiment. Distinguish exposure, engagement, conversion and causal lift.

## 15. Suggested release roadmap

### Milestone 0: Architecture and benchmark spike

- Confirm repository layout and licence policy.
- Build media ingestion and clip sampling prototype.
- Create the 30-clip development set and plan for the 80-clip evaluation set.
- Benchmark Qwen3-VL, Grounding DINO, SAM 2.1, AllTracker, TAPIR and OpenCV.
- Test deterministic poster insertion.
- Record hardware, quality, cost and licences.

Exit: a reproducible poster-placement proof of concept on permitted footage.

### Milestone 1: P0 local alpha

- Local ingestion and archive index.
- Scene and opportunity browser.
- Manual surface selection.
- Planar placement editor.
- Deterministic rendering.
- QA report.
- Placement recipe and provenance.
- Local export.

Exit: an independent creator can complete a simple placement without developer assistance.

### Milestone 2: Sponsor segment alpha

- Sponsor asset library.
- Creator-provided segment builder.
- Duration and output validation.
- Platform checklist and assisted YouTube pilot workflow.
- Approval and reporting.

Exit: an eligible creator can prepare a separate sponsor segment and complete the platform's own association workflow.

### Milestone 3: Public open-source beta

- Installers, CLI and docs.
- Model manifests and licence notices.
- Reproducible benchmark report.
- Issue templates and contribution guide.
- Telemetry off by default.
- Security and privacy review.

Exit: independent users can install, run locally and export their own video assets.

### Milestone 4: Ecosystem expansion

- Batch archive operations.
- Timeline interchange.
- Creator-owned player.
- Static 3D insertion.
- Optional hosted inference.
- More platform adapters.

Exit: repeated use across multiple creator formats and distribution channels.

## 16. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Platform feature is invite-only or changes | Separate adapter and assisted manual workflow; never promise unsupported API capability |
| Creator cannot legally alter source content | Rights declarations, ownership audit, original-media preservation and takedown process |
| Tracking and masks are unreliable | Deterministic fallback, manual corrections, confidence display and benchmark gates |
| AI damages logos or text | Exact artwork restoration and automated/logo review |
| Model weights are non-commercial | Checkpoint-level registry and release block |
| High GPU requirements exclude creators | CPU/basic path, model tiers and optional rented compute |
| Processing costs exceed value | Archive shortlist, scene sampling, per-job caps and time/cost telemetry |
| Creator backlash | Opt-in, disclosure, creator veto and no synthetic endorsement |
| Measurement is overstated | Separate delivery metrics from attribution and expose sample limitations |
| Marketplace distracts from core | Marketplace remains optional and later phase |
| Security breach exposes archives | Local default, least privilege, secure token handling and explicit sharing |

## 17. Open product decisions

These decisions require prototypes or creator research. They should not block the initial local alpha where a safe default exists.

1. Which creator formats and surface types deliver the highest useful-placement rate?
2. Which local model profile covers the largest share of ordinary creator hardware?
3. Does AllTracker outperform TAPIR plus geometric tracking enough to justify its resource requirements?
4. Is a desktop editor or CLI-first workflow the best initial entry point for the target creator?
5. Which editing formats should be supported first: OpenTimelineIO, interchange XML, rendered master, or all three?
6. Which jurisdictions and content categories are in the first public policy profile?
7. Which platform APIs provide reliable, permitted upload and reporting capabilities?
8. How should creator-owned player integrations handle ad blocking, consent, geographic rules and caching?
9. What monetisation model best sustains maintenance without making the core dependent on a marketplace?

## 18. Acceptance criteria for the first public beta

The beta is acceptable only when:

- A creator can install it using published instructions.
- A creator can import an authorised video without modifying the original.
- The tool can index scenes and display candidate frames.
- A creator can select a flat surface and manually correct its geometry.
- A creator can place exact brand artwork and preview it.
- The renderer can export a new master with original audio preserved.
- A quality report is generated.
- The creator can approve or reject the output.
- The saved recipe records source, asset, model and render provenance.
- The project can be reopened and the recipe reproduced within defined tolerances.
- The user can delete local project data.
- The installer does not bundle any model weight whose commercial and redistribution terms have not passed review.
- Documentation clearly explains the difference between an enhanced export and platform-native dynamic sponsorship.
- No publishing action occurs without explicit creator approval.

## 19. Documentation and implementation follow-ups

After this PRD is accepted, create:
- Architecture decision records (ADRs) for application shell, media pipeline, placement schema, model registry and local storage.
- Machine-readable model manifests with pinned versions and checkpoint licence status.
- Benchmark harness and evaluation protocol.
- Threat model and privacy data-flow diagram.
- Creator rights and disclosure checklist templates.
- Installation guide and supported hardware profiles.
- Contribution guide and issue templates.

## 20. References and source-of-truth policy

Official platform and upstream repository documentation is the source of truth. Product behaviour and licence status must be rechecked when pinning dependencies or releasing binaries.

- YouTube Dynamic Brand Segments help: https://support.google.com/youtube/answer/17415761
- YouTube Data API: https://developers.google.com/youtube/v3
- YouTube Analytics API: https://developers.google.com/youtube/analytics
- Qwen3-VL: https://github.com/QwenLM/Qwen3-VL
- Grounding DINO: https://github.com/IDEA-Research/GroundingDINO
- SAM 2: https://github.com/facebookresearch/sam2
- SAM 3: https://github.com/facebookresearch/sam3
- AllTracker: https://github.com/aharley/alltracker
- TAPNet/TAPIR: https://github.com/google-deepmind/tapnet
- Video Depth Anything: https://github.com/DepthAnything/Video-Depth-Anything
- Depth Anything 3: https://github.com/ByteDance-Seed/Depth-Anything-3
- PaddleOCR: https://github.com/PaddlePaddle/PaddleOCR
- Whisper: https://github.com/openai/whisper
- VACE: https://github.com/ali-vilab/VACE
- OpenCV: https://github.com/opencv/opencv
- COLMAP: https://github.com/colmap/colmap
- PySceneDetect: https://github.com/Breakthrough/PySceneDetect
- FFmpeg: https://github.com/FFmpeg/FFmpeg
- OpenTimelineIO: https://github.com/AcademySoftwareFoundation/OpenTimelineIO
- Tauri: https://github.com/tauri-apps/tauri

This PRD is the current product specification, not evidence that a capability is implemented. Any change to the north star, platform assumptions, licence policy or P0 scope should be reflected here and, where relevant, in VISION.md.


## 21. Latent-space programming research track

**Priority:** P2 research only. This section does not move LSP into the P0 product scope or claim that it is implemented.

### 21.1 Purpose and scope

Investigate whether a planner can safely program a compatible frozen video generator's internal representations to improve difficult local placement tasks beyond the strongest deterministic and ordinary masked-editing routes.

LSP is distinct from prompt-only video generation and distinct from ordinary masked inpainting. It requires a model-specific inference adapter that can inspect and modify declared intermediate states during generation, such as encoder features, noisy latents and supported attention representations. The exact available states must be verified per model and version.

Initial target tasks:
- Local repair around an already approved placement boundary.
- Reduce local illumination, shadow or reflection mismatch.
- Improve feature/geometry consistency during camera movement.
- Preserve object appearance and foreground ordering through occlusion.

Out of scope for the initial experiment:
- Generating or altering creator endorsements.
- Changing a person's apparent actions, face, body or speech.
- Generating or redrawing logos, packaging, product labels or legal copy.
- Full-scene regeneration where a smaller deterministic or masked edit is sufficient.
- Training or updating the generator's weights.

### 21.2 Functional requirements

**FR-11: Model capability manifest**
- Every candidate adapter must declare model/checkpoint identity, immutable revision, hashes, licences, runtime, hardware requirements and supported latent hook points.
- Every skill must be individually declared and versioned.
- Unsupported or unverified operations must fail closed.
- Model weights remain frozen throughout latent-program execution.

**FR-12: Typed latent program**
- The planner emits a typed declarative program, not arbitrary Python, shell, notebook or code execution.
- The schema binds operations to explicit masks, source time ranges, coordinate systems, tensor stages and capability IDs.
- Static validation checks bounds, operation order, tensor layout, frame range, region constraints and resource budgets before execution.
- No network, filesystem or unrestricted process access is available to the program.

**FR-13: Region and time confinement**
- Writable regions must be subsets of the creator-approved mask.
- Protected regions and frames are immutable to latent operations.
- Empty, invalid, out-of-range or ambiguous masks cause rejection.
- Every operation records its exact spatial/temporal scope.

**FR-14: Exact asset preservation**
- Approved brand assets and legal text are never regenerated as authoritative content.
- The exact source artwork is restored by deterministic compositing after refinement.
- Output is rejected if exact asset restoration, protected-region checks or final QA fail.

**FR-15: Human approval and provenance**
- Latent outputs are drafts, never approved or publish-ready by default.
- Persist program hash, planner/model versions, generator/checkpoint hash, adapter revision, operation trace, masks, source and asset hashes, seeds, settings, resource use, QA and approvals.
- Material edits invalidate prior approval.

**FR-16: Runtime budgets and failure handling**
- Enforce limits on frames, tensor dimensions, iterations, wall-clock time, VRAM and output size.
- Support cancellation and guaranteed hook/resource cleanup.
- Failures must not mutate source media or corrupt the local project.

### 21.3 Architecture placement

LSP is an optional refinement branch after the deterministic preview and initial QA diagnosis. It does not replace perception, surface selection, tracking, source-media management or the final compositor.

The model-adapter boundary is capability-driven. The initial runtime proposal and typed operation set are documented in:

- [Latent Program Runtime](docs/architecture/LATENT_PROGRAM_RUNTIME.md)
- [ADR-0001: Latent Program Interface](docs/adr/ADR-0001-LATENT-PROGRAM-INTERFACE.md)

VACE/Wan2.1 remains a separate candidate masked-generation route. It must not be described as LSP unless a specific implementation independently exposes the required hooks and passes conformance tests.

### 21.4 Candidate model and licensing

MiniMax H3 is the first research candidate because the LSP project presents demonstrations using it and the public model card describes released video model weights, a Qwen3-VL-32B-based encoder, visual/audio VAE components and a 33B-parameter dense Omni Transformer.

However, MiniMax H3 is released under a Community License Agreement, not Apache or MIT. The published agreement excludes the EU, UK, Republic of Korea and USA from its default Applicable Territory and imposes downstream-use, safeguards, redistribution, attribution and commercial requirements. It also restricts use of H3 outputs to improve other AI models. The project must not bundle H3, enable it as a global default, or make it available in excluded territories without separate authorization and legal review.

Official sources:
- LSP project: https://latent-space-programming.github.io/
- H3 model card: https://huggingface.co/MiniMaxAI/MiniMax-H3
- H3 licence: https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE

India is not among the excluded territories named in the reviewed agreement, but this does not eliminate its other contractual requirements. A globally distributed product should prefer an alternative model with compatible terms where one is technically suitable.

The LSP project page was published on 29 December 2026 and states that the full paper is forthcoming. Treat published demonstrations and metrics as author-reported evidence. Do not claim third-party replication or product performance.

### 21.5 Benchmark and release gate

Use a controlled comparison between:
- Deterministic geometric tracking and compositing.
- Strong tracking/masking plus deterministic compositing.
- Conventional masked video editing without latent-program interventions.
- The LSP-enabled adapter.
- An expert-created reference.

Use the same clips, artwork, masks, output settings and blinded review protocol. The proposed held-out set follows Section 12.1. Do not tune on the held-out set.

The LSP route must pass all exact-asset, protected-region, source-preservation and provenance gates. It must show a repeatable held-out improvement in a pre-registered difficult task and reduce median creator correction time by at least 20%, or meet an equivalent pre-agreed creator-value threshold, without an unacceptable compute/latency penalty.

Protocol: [Latent Editing Benchmark](docs/benchmarks/LATENT_EDITING_BENCHMARK.md).

### 21.6 Research sequencing

1. Audit the full LSP paper and reproducibility materials when released.
2. Inspect H3 and at least one alternative model for stable internal hook access and licensing fit.
3. Start with read-only tensor probes; measure shape, memory, timing and output invariance.
4. Prove one bounded latent operation on synthetic clips.
5. Implement the typed runtime and conformance tests.
6. Run the held-out benchmark and publish failures as well as wins.
7. Make an explicit adopt/defer/reject decision before exposing the capability in the product UI.

The research plan is [LSP Reproduction Plan](docs/research/LSP_REPRODUCTION_PLAN.md). This work must not delay the P0 local alpha or the existing deterministic placement benchmark.

## 22. Updated research and release status

The LSP runtime, adapter, benchmark and program schema are documentation proposals only. No executable implementation, benchmark run, model integration, licence approval or creator-facing capability is implied by these requirements. The product status remains product definition and technical validation until code and evidence demonstrate otherwise.
