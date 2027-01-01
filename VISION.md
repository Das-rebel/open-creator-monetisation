# Vision

**Status:** Proposed north star  
**Project:** Open Creator Monetisation  
**Repository:** Das-rebel/open-creator-monetisation  
**Last updated:** 1 January 2027

## 1. The vision

Make every creator's video archive a usable, creator-controlled commercial asset.

Creators have spent years producing videos that continue to attract attention after publication. Yet monetisation opportunities are often tied to the moment a video is made, to a platform's own advertising products, or to a creator's ability to negotiate and execute sponsorships manually.

Open Creator Monetisation aims to give creators an open, local-first toolkit to rediscover, prepare, update and distribute commercial opportunities across their existing video libraries.

A creator should be able to select an archive, discover suitable scenes, bring their own sponsor or product, prepare an appropriate sponsorship format, inspect every change, and decide where the resulting asset is published.

The product should be useful to an individual creator with no agency, no existing brand network, and no expensive GPU. It should also provide stable interfaces that editing applications, agencies, networks and other developers can extend.

## 2. Mission

Build open-source infrastructure that makes existing creator video libraries easier to monetise, while keeping media, decisions and commercial relationships under creator control.

## 3. The problem

The current workflow is fragmented:

- Creators may have hundreds or thousands of old videos but no systematic way to find commercially useful scenes.
- Sponsorships are often sold one video at a time, even when an archive contains repeatable formats and surfaces.
- Re-editing old content is labour-intensive and difficult to reproduce.
- Product insertion can require specialist compositing, tracking, masking and quality control.
- Platform-native monetisation features are unevenly available and controlled by each platform.
- Generative editing can damage logos, packaging, text, hands, faces, scene continuity or the original footage.
- Hosted tools may require creators to upload valuable unreleased media and depend on a proprietary service.
- Creators lack portable records of which assets, models, versions and approvals produced a particular export.

The project addresses the workflow and infrastructure gap. It does not assume that every old video can or should be monetised.

## 4. Who the project serves

### Primary users

**Independent creators**
- Video creators, educators, reviewers, podcasters, cooking channels, gaming creators and other archive-heavy publishers.
- Individuals and small teams who need a practical workflow rather than enterprise ad-tech software.
- Creators with limited hardware who need CPU-friendly discovery and optional hosted compute.

**Creator production teams**
- Editors, channel managers and small agencies managing multiple creator archives.
- Teams that need repeatable approvals, asset rules and export records.

### Secondary users

**Brands and agencies**
- Teams providing approved artwork, product assets, category restrictions, campaign requirements and budgets.
- Buyers who need clear delivery records and honest measurement.

**Developers and platform operators**
- Editing software vendors, self-hosted video operators, model providers and community contributors.
- Developers building integrations, model adapters, quality checks or alternative user interfaces.

## 5. The product promise

A creator can:

1. Import video files they own or are authorised to process.
2. Build a searchable index of their archive.
3. Find scenes and surfaces that may support an appropriate sponsorship.
4. Bring approved sponsor assets, affiliate products, their own products, courses or services.
5. Choose a monetisation route that is actually supported by the destination platform.
6. Preview and correct a proposed placement.
7. Render a reproducible export or prepare a separate creator-led sponsor segment.
8. Review the result, disclosure, rights and provenance records.
9. Publish through a supported creator-controlled workflow.
10. Retain their original files, project data and exported assets.

The software recommends opportunities; it does not decide what a creator endorses, make claims on their behalf, approve its own output, or publish without the creator's explicit action.

## 6. Two distinct publishing paths

These paths must not be conflated.

### A. Platform-native dynamic sponsorship

Some platforms may provide a native mechanism to attach a separate sponsor segment to an existing upload. Where the creator is eligible and the platform authorises the workflow, the software can help prepare the segment, validate its format, organise assets and guide the creator through the platform's own interface.

The platform controls eligibility, playback, targeting, reporting and availability. An integration must never claim that an ordinary upload API can silently replace or rewrite an existing video.

YouTube's Dynamic Brand Segments documentation is an example of a platform-controlled workflow. Its documented eligibility and operating requirements can change. The implementation must check current official documentation and the creator's account eligibility at the time of use.

### B. Creator-controlled enhanced export

The software can create a new video master with an approved insertion, sponsor message or other edit. The creator can use that export on a supported channel, in a new upload, on their own site, or in another authorised distribution workflow.

An enhanced export is a new media asset. It does not automatically inherit the original upload's URL, comments, watch history, views or monetisation state.

The UI must explain this distinction before export.

## 7. Product philosophy

### Creator ownership first

Creators own or control their footage, decide which brands may appear, approve every placement, and choose where the result is published. They can export their data and remove local project records.

### Local-first, cloud-optional

The default workflow should process media locally wherever practical. Hosted inference and rendering are optional accelerators, not requirements for using the product.

### Open core, open interfaces

The application, core pipeline, placement schema and model adapters should be open source. A commercial service may offer convenience, support, hosting, campaign operations or analytics, but the basic product must remain independently usable.

### Deterministic before generative

Use explicit geometry, masks, tracking, rendering and compositing wherever these meet the quality bar. Generative refinement is an opt-in exception for difficult regions, not the default renderer.

### Exact brand assets

Approved logos, labels, packaging and legal text must come from the brand's supplied assets or an explicitly approved source. Generative models must not invent or redraw them.

### Human approval is mandatory

AI may propose, rank, track, render and check. It must not approve its own output or publish it. Creator approval is required; brand approval is required where the campaign agreement says so.

### Honest measurement

The product must distinguish delivery, correlation and causal lift. A click, code use or search trend does not prove that an in-scene placement caused a purchase. Survey limitations and sample sizes must be visible.

### No silent training

Creator footage, transcripts, analytics, sponsor material and project files must not be used to train or fine-tune models without a separate, explicit, informed opt-in.

## 8. What makes this different

The differentiator is not a claim to have the best video generation model.

The project aims to combine:

- Archive-wide discovery rather than one-off clip editing.
- Local-first operation and creator-controlled storage.
- Portable, reproducible placement recipes.
- A multi-model architecture with model and checkpoint provenance.
- A unified workflow for platform-native segments and enhanced exports.
- Practical CPU, modest-GPU and high-performance execution profiles.
- Open adapters for editing tools, players and publishing workflows.
- Rights, disclosure, approval and quality records built into the workflow.
- An optional marketplace and hosted service that never becomes mandatory.

The long-term defensible asset could be the open placement format, integration ecosystem, creator trust, opt-in evaluation data, and accumulated evidence about which workflows pass quality checks at acceptable cost. It is not exclusive ownership of creator footage.

## 9. What we are not

- Not a platform that promises to edit any existing upload in place.
- Not a downloader or scraper for arbitrary platform videos.
- Not a service that manufactures creator endorsements or clones voices.
- Not a general-purpose video foundation model.
- Not an automatic ad network that inserts brands without creator approval.
- Not a mandatory marketplace or revenue-share scheme.
- Not a tool that uses uploaded content for training by default.
- Not an analytics product that overstates attribution.

## 10. Open-source and licensing commitment

The intended licence for first-party application code, core libraries, schemas and adapters is Apache License 2.0, subject to the repository's actual LICENSE file and any future component-specific notices.

Third-party model code, model weights, datasets, sample footage, fonts, codecs and dependencies retain their own terms. An Apache-licensed application does not make third-party weights or data Apache-licensed.

Every model integration must identify:
- Source repository and exact version or commit.
- Code licence.
- Checkpoint/weight licence and model-specific terms.
- Commercial-use status.
- Redistribution and download conditions.
- Dataset provenance where relevant.
- Required notices and attribution.
- Whether the model can be bundled, downloaded by the user, or only accessed through an external provider.

The project will not bundle non-commercial or otherwise incompatible assets in a release intended for commercial creator workflows.

## 11. Long-term direction

### Layer 1: Open creator toolkit

Archive scanning, opportunity discovery, sponsor segment preparation, placement editing, deterministic rendering, quality checks and portable project files.

### Layer 2: Integration ecosystem

Editing applications, creator-owned players, platform adapters, model providers, brand asset systems and campaign reporting interfaces.

### Layer 3: Optional commercial services

Hosted GPU rendering, backup and collaboration, sponsor discovery, campaign management, enterprise deployment and advanced analytics.

These layers must remain separable. A creator must be able to use Layer 1 without subscribing to Layer 3.

## 12. Measures of success

The project should measure creator utility and output quality, not only downloads or model demos.

**Creator success**
- Time to scan and index an archive.
- Percentage of discovered opportunities creators consider useful.
- Time from selecting a scene to an approved export.
- Percentage of creators who complete a real monetisation workflow.
- Repeat usage across multiple archive videos.
- Creator satisfaction and trust.

**Technical success**
- Surface detection precision and recall.
- Tracking drift and reprojection error.
- Mask and occlusion quality.
- Logo and text fidelity.
- Flicker and temporal consistency.
- First-pass approval rate.
- Human correction minutes per placement.
- Render time, memory and compute cost by hardware tier.
- Reproducibility of a saved recipe.

**Ecosystem success**
- Independent installations and contributors.
- Model and platform adapters maintained by contributors.
- Third-party integrations using public schemas.
- Successful operation without a central service.

**Commercial success**
- Optional hosted processing usage.
- Repeat brand campaigns where creators opt in.
- Creator revenue generated through supported workflows.
- Sustainable paid support and enterprise deployments without gating the open-source core.

## 13. Strategic test

The project is succeeding when an ordinary creator can take an old video archive, find a genuine monetisation opportunity, prepare a high-quality and properly disclosed asset, approve it, distribute it through a supported route, and retain control of the underlying work—without needing our marketplace or cloud service.

That is the north star.


## 14. Programmable generative models as a future capability

The long-term technical direction may include programmable access to a generative model's internal representations, not only prompt-based generation or conventional masked editing. Latent-space programming (LSP) is one research direction: a planner can express bounded constraints as a program over a frozen model's intermediate states, inspect the decoded result, and revise the program.

For this project, that capability is relevant only where it improves a creator-approved placement: for example, a difficult local boundary, scene-consistent repair, motion-aware feature alignment, or an occlusion transition that conventional tracking and compositing cannot handle economically.

This does **not** change the product's north star. Open Creator Monetisation remains an archive-to-revenue workflow and creator-control layer, not a general-purpose video generation model or an LSP research lab.

The following boundaries are strategic requirements:

- Deterministic geometry, masks, tracking and compositing remain the default.
- LSP is an optional, model-specific research adapter, not a baseline dependency.
- A model must expose inspectable and safely modifiable internal states before it can claim LSP capability. A VAE or a masked-generation API alone is not proof.
- The generator stays frozen during a latent-program job.
- Exact supplied brand artwork, logos, product labels and legal text are restored from their approved source assets after any generative operation.
- Face, body, speech, apparent action and endorsement regions remain protected by default.
- Programs are typed, bounded, auditable and incapable of arbitrary code execution.
- Every output remains an unapproved draft until the creator reviews it.
- Model code, weights, output terms, regional permissions and distribution rights are evaluated separately.

The current LSP project page is a research reference, not a shipped dependency. Its page is dated 29 December 2026 and states that the full paper is forthcoming. MiniMax H3 is a candidate for reproducing the demonstrations, but its Community License Agreement has territorial and commercial restrictions that prevent treating it as a globally uniform default. Alternative model adapters should be explored.

The project will adopt LSP only if a controlled, held-out benchmark shows repeatable creator value over deterministic and conventional masked-editing baselines, while meeting exact-asset integrity, protected-region, provenance, latency and licensing requirements.

Research specifications:
- [Latent Program Runtime](docs/architecture/LATENT_PROGRAM_RUNTIME.md)
- [LSP Reproduction Plan](docs/research/LSP_REPRODUCTION_PLAN.md)
- [Latent Editing Benchmark](docs/benchmarks/LATENT_EDITING_BENCHMARK.md)
- [ADR-0001: Latent Program Interface](docs/adr/ADR-0001-LATENT-PROGRAM-INTERFACE.md)
