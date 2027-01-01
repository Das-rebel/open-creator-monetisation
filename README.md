# Open Creator Monetisation

**Open-source, local-first software that helps creators unlock value from their existing video archives.**

The project is building an accessible toolkit for scanning old videos, finding sponsorship opportunities, preparing creator-led sponsor segments, inserting brand-approved assets into creator-controlled video exports, and measuring the resulting campaigns.

The software is designed to work without a mandatory marketplace, proprietary cloud account, or single AI provider. Creators retain control of their footage, assets, placement decisions, approvals, and publishing.

## Start here

- [Vision](VISION.md) — why the project exists, the principles it protects, and the long-term direction.
- [Product Requirements Document](PRD.md) — user journeys, scope, requirements, architecture, models, evaluation, and release gates.
- [Latent Program Runtime](docs/architecture/LATENT_PROGRAM_RUNTIME.md) — proposed model-adapted runtime and safety boundaries for LSP research.
- [LSP Reproduction Plan](docs/research/LSP_REPRODUCTION_PLAN.md) — evidence review, model feasibility, staged experiments, and go/no-go criteria.
- [Latent Editing Benchmark](docs/benchmarks/LATENT_EDITING_BENCHMARK.md) — controlled comparison protocol and acceptance gates.
- [ADR-0001](docs/adr/ADR-0001-LATENT-PROGRAM-INTERFACE.md) — architecture decision to keep LSP experimental and outside P0.
- [License](LICENSE) — Apache License 2.0.

## The core distinction

There are two different publishing paths:

1. **Platform-native dynamic sponsorship:** prepare a separate sponsor segment and help an eligible creator use a platform's own workflow to associate it with an existing video. The platform controls playback and eligibility. The software must not imply that it can replace or silently edit an existing upload.
2. **Creator-controlled enhanced export:** create a new, approved video master with a product placement or other sponsorship edit. The creator decides where and how that version is published. This does not preserve the original upload's URL or platform history automatically.

Both paths matter. They must remain technically and operationally distinct.

## Project status

**Stage: product definition and technical validation.** The documents describe the intended product and candidate architecture. They are not a claim that the application, integrations, model benchmarks, or commercial workflows have been implemented.

## Design principles

- Local-first processing and privacy by default.
- Creator consent and approval before publication.
- Reproducible, inspectable placement recipes.
- Deterministic compositing before generative editing.
- Model-provider neutrality and explicit model/weight licence checks.
- No training on creator footage without separate, explicit opt-in.
- Optional commercial services; no mandatory marketplace.

## Contributing

The project is being specified before implementation. Contributions should start with the vision and PRD, then propose a scoped issue or design change. Do not submit creator footage, private sponsor assets, credentials, or copyrighted datasets unless the submitter has the right to share them and the contribution explicitly documents those rights.

See the PRD for the current proposed architecture and validation plan.


## Latent-space programming status

Latent-space programming is documented as a gated research track, not an implemented feature or a dependency. Deterministic placement remains the default. The project will only adopt LSP after model-hook feasibility, licensing, exact-asset integrity, and held-out benchmark gates pass.
