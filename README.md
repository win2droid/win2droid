# Win2Droid

**Researching and documenting PC game compatibility on Android.**

Win2Droid is a community-oriented project for collecting reproducible compatibility observations and benchmark results for PC games running on Android through Windows-compatibility frontends. It aims to make the device, frontend, runtime, graphics-driver, game-configuration and test-environment details visible alongside measured results, so comparisons rest on evidence rather than isolated reports.

## Why this project exists

Compatibility information for PC games on Android is often scattered across forum posts, videos and personal notes. Those reports rarely include enough detail to reproduce the result: the exact device, frontend version, driver, renderer, game build, graphics settings, power state and measurement method may all be missing.

Win2Droid is being built to record those details together, preserve provenance, and distinguish measured facts from user-reported or unknown values. The goal is a catalogue where a result can be inspected, compared and reproduced.

## Project components

| Repository | Responsibility |
|---|---|
| [**atlas**](https://github.com/win2droid/atlas) | Website, platform API, game and device catalogue, submissions, upload security, moderation and publication. |
| [**benchmark-engine**](https://github.com/win2droid/benchmark-engine) | Frontend diagnostic parsers, normalized configuration facts, telemetry validation and deterministic benchmark calculations. |
| [**analysis**](https://github.com/win2droid/analysis) | Optional evidence-bound analysis of benchmark results, malware scan reports and security workflow findings. Advisory only. |

Each component has its own history, release lifecycle and contribution process. This repository is the project landing page and the Git superproject that pins the three components for coordinated development.

## How the components fit together

```mermaid
flowchart TD
  U[Contributor] --> W[Atlas website]
  W --> A[Atlas platform API]
  A --> Q[Private quarantine]
  Q --> S[ClamAV and deterministic archive policy]
  S --> X[Bounded isolated extraction]
  X --> E[Benchmark engine]
  E --> V[Atlas contract and metric validation]
  V --> AI[Optional analysis service]
  V --> M[Human moderation]
  AI --> M
  M --> DB[(Atlas database)]
  DB --> P[Sanitized public catalogue]
```

The intended flow is deliberately split by responsibility:

- **Atlas** owns accounts, submissions, upload security, workflow state, moderation and publication.
- The **benchmark engine** receives only approved, bounded extracted artifacts. It parses configuration facts and calculates metrics deterministically; it does not receive original archives or database access.
- The **analysis service** receives minimized, authorized evidence and returns advisory findings. It never sets malware verdicts, changes metrics, releases quarantine or publishes content.

AI output is treated as untrusted and advisory. Deterministic code and authorized humans remain authoritative for security, measurements, workflow transitions and publication.

## What a record is intended to capture

Depending on what the frontend and telemetry actually expose, a published record is designed to include:

- Game title and build, test scenario and methodology.
- Android device, SoC, GPU and driver details.
- Windows-compatibility frontend and runtime versions.
- Renderer, translation layers and relevant environment settings.
- Resolution, render scale, graphics preset and individual settings.
- Power mode, charger state and thermal conditions where available.
- Measured performance with metric definitions, sample counts, validity and provenance.
- Explicit unknown or conflicting values instead of guessed defaults.

Missing data stays missing. A configured setting is not treated as proof that it loaded or took effect.

## Current status

Win2Droid is in early development. The repositories currently contain architecture, contracts, schemas, documentation and starter implementations. The following are **not yet complete**:

- Real frontend parsers and validated fixtures in the benchmark engine.
- Production metric algorithms and extensive golden/edge-case tests.
- Atlas authentication, database migrations, upload intake, ClamAV integration, isolated extraction, moderation and publication workflows.
- The Analysis service's authenticated execution endpoint, provider adapters and operational controls.

Nothing in this project should be treated as production-ready or as an operational compatibility database yet. The documentation describes intended behavior and boundaries; the tested implementation is the authority on what actually works.

## Documentation

- [Atlas documentation index](https://github.com/win2droid/atlas/blob/master/docs/00_DOCS_INDEX.md)
- [Atlas architecture](https://github.com/win2droid/atlas/blob/master/docs/ARCHITECTURE.md)
- [Atlas security model](https://github.com/win2droid/atlas/blob/master/docs/SECURITY.md)
- [Benchmark engine specification](https://github.com/win2droid/benchmark-engine/blob/master/docs/BENCHMARK_ENGINE_SPEC.md)
- [Benchmark data contracts](https://github.com/win2droid/benchmark-engine/blob/master/docs/DATA_CONTRACTS.md)
- [Analysis API contract](https://github.com/win2droid/analysis/blob/master/docs/API_CONTRACT.md)
- [Analysis runtime specification](https://github.com/win2droid/analysis/blob/master/docs/RUNTIME_AI_SPEC.md)

## Contributing

Contributions are welcome in the component repositories. Each repository has its own `CONTRIBUTING.md` and development workflow.

- Open changes against the repository that owns the behavior.
- Keep changes focused and include tests and documentation updates.
- Use Conventional Commits and short-lived branches.
- Never commit credentials, private uploads, raw diagnostic logs, malware samples or copyrighted game files.
- Use synthetic or sanitized fixtures only.
- Never execute uploaded executables, libraries, scripts, installers or archive members.

If you are unsure which component owns a change, open an issue in the repository that seems closest and describe the behavior you want to change.

## Security and privacy

- Original uploads and raw diagnostics are intended to remain private and quarantined.
- Archive limits, malware scanning and deterministic policy decide whether processing may continue.
- Uploaded content is never executed or loaded.
- Runtime AI analysis receives only minimized, authorized evidence and cannot make security or publication decisions.
- Public records are sanitized projections, not raw uploads or private scanner evidence.

## License

Copyright 2026 rrkroms. All public Win2Droid repositories are licensed under the [Apache License 2.0](LICENSE). The license text is duplicated in each component repository, since each one is distributed independently.

## Repository layout

```text
win2droid/                         # this public landing page and superproject
├── .gitmodules                    # public component repository URLs
├── LICENSE                        # Apache License 2.0
├── README.md
├── atlas/               # submodule
├── benchmark-engine/    # submodule
└── analysis/            # submodule
```

Clone the complete set with:

```powershell
git clone --recurse-submodules https://github.com/win2droid/win2droid.git
```

The three component repositories can also be cloned and developed independently.
