<p align="center">
  <a href="https://harperz9.github.io/">
    <img src="docs/media/banner-workspace.svg" alt="Workspace: Reusable workspace guidance and unified architecture map for HarperZ9." width="100%">
  </a>
</p>

<p align="center">
  Part of the <a href="https://harperz9.github.io/">HarperZ9 five-flagship ecosystem</a> |
  Flagship: <a href="https://harperz9.github.io/">harperz9.github.io</a> |
  <a href="docs/media/ecosystem-plate.svg">Ecosystem architecture plate</a>
</p>

# Workspace guidance

This repository publishes reusable workspace guidance and the unified architecture map for Zain Dana Harper's five-flagship ecosystem ([harperz9.github.io](https://harperz9.github.io/)). An operator may keep additional private instructions and ownership records locally; this public copy does not replace them or authorize an action. A session rooted here inherits this layer subject to its actual instruction hierarchy, and each project is its own standalone repository with its own instructions and verification gates.

<p align="center">
  <a href="https://harperz9.github.io/">
    <img src="docs/media/ecosystem-plate.svg" alt="Unified 5-Flagship Ecosystem Architecture: BuildLang 2.0.0, The Playground (Superframe), The Flywheel, The Commons (CMMNS), and harperz9.github.io" width="100%">
  </a>
</p>

## One unified 5-flagship ecosystem

All active repositories connect into one deterministic, verifiable organism anchored at [harperz9.github.io](https://harperz9.github.io/):

| Flagship | Repository | Role in the ecosystem | Verified 2026-12-01 scale |
| --- | --- | --- | --- |
| **BuildLang** | [HarperZ9/buildlang](https://github.com/HarperZ9/buildlang) | Self-hosted deterministic systems and GPU language (`buildc 2.0.0`) and storage engine (`compiler/` holds only the historical Rust bootstrap seed); the entire tool ecosystem is actively compiling into native BuildLang 2.0.0 | `selfhost/`, `port/`, `universe/`, `suite/`, `buildc port` 12-language deterministic migration (`18/18` byte-for-byte parity, `14/14` fail-closed refusals), `Debuild` (`N87`), `BuildDB`/`BuildQL` (`qdb`), `0`-ULP special functions (`N29`), defensive PQC/NTT/LLL kernels (`N86`), `superopt-cert/v1` |
| **The Playground** | [HarperZ9/superframe](https://github.com/HarperZ9/superframe) | C++23 + BuildLang rendering, optics, sound, dynamic type, physics, and simulation engine | `40/40` bit-exact `0`-ULP `native/bld/` modules verified against C++23, `RAW` DX12 Skyrim/FO4 bridge (`v7.0` 4K RILSS 8.5-4K + 48 kHz FDN-8 + GPU trails), `Low Water` narrative RPG + deterministic civilization/moral-settlement layer (`N67`) |
| **The Flywheel** | [HarperZ9/flywheel](https://github.com/HarperZ9/flywheel) | Accountable verification, evaluation harness, and receipt sealing | Pure-stdlib MIT `durable_log_rag` (`N76`/`N82`, `100%` Recall-at-1), `pqc_security_oracle` (`N86`), `engine-receipt/1` cryptographic trails, `28/28` native audit, `26/26` interop wire-check |
| **The Commons** | [HarperZ9/cmmns](https://github.com/HarperZ9/cmmns) | Local-first archival, provenance capture extension, and multi-site study pipeline | Direct multi-site `.mp4`/`.flac`/transcript study pipeline (`178K+` indexed corpus, `19K+` comments; `356K+` corpus pointers, `4.44M+` turns) feeding `BuildDB` and `The Flywheel` |
| **Front Door** | [HarperZ9/HarperZ9.github.io](https://github.com/HarperZ9/HarperZ9.github.io) | Live browser showcase, interactive tools, architecture atlas, and empirical studies | Single entry point linking all four code flagships, companion tools, and preregistered research |

## Read in this order

1. `AGENTS.md` (or `CLAUDE.md`): the workspace canon, verification discipline, safety and hygiene checks, and launch order.
2. `ECOSYSTEM.md`: how BuildLang, The Playground, The Flywheel, The Commons, and companion tools compose.
3. `MISSION.md`: what Zain Dana Harper is building and why.
4. `CREDO.md`: the principles the tools instantiate.
5. `WORKSPACE-INDEX.md`: repository classes, public vs local boundaries, and repo-selection rules.
6. `public/flywheel/GETTING-STARTED.md`: first thirty minutes with the verification harness.

## Operating shape

State is file-backed, local, and explicit. Do not assume a model has hidden awareness of prior sessions or roadmaps. Load this root layer, then the target repository's own instructions, and run `git status` before editing. Never commit `.env`, keys, tokens, browser profiles, local databases, or credential files. Private research, secrets, and local operator-only material stay local and never cross the public boundary.
