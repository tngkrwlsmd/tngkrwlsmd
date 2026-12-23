[한국어](README.md) · **English** · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

# YoungMin Jeon · 전영민

**Data & Systems Developer** · `Python` `SQL` `Linux` `Windows`

I have experience building and validating medical data at a university hospital, and am broadening my skills in system operations, workflow automation, software development, and verification through personal projects.

## Experience

- **Information Systems Department, Jeonbuk National University Hospital** (2026.05–2026.10) — Oracle·PostgreSQL-based CDW data processing and consistency validation, OMOP-CDM, K-CURE cancer clinical data construction

## Education

- Jeonbuk National University Attached High School — graduated
- **Jeonju University, Department of Computer Engineering** — graduated (2026.02)

## Projects

In my recent personal projects, I define goals and requirements, system architecture, approval and permission boundaries, and verification criteria, and collaborate with AI agents to implement, test, and improve them. Below, product features and verification scope are distinguished.

### System Operations and Remote Control

**[Better Remote Commander (BRC)](https://github.com/tngkrwlsmd/better-remote-commander)** — Self-hosted remote control and MCP relay (personal project)

- Connects Windows, Linux, and macOS devices and containers to a self-hosted SQLite relay over outbound WebSocket, with `/admin` management screens and `/auth/clients`·`/auth/apikeys` for devices, OAuth clients, and API keys
- Provides OAuth 2.0 + PKCE, API keys, per-device permissions, audit logs, and 10 MCP tools for AI (device listing, project context, search, file reading and editing, Git, command execution, long-running jobs, checks, and worktrees), with Windows PowerShell session reuse
- Manages per-device connections, remote commands, file inspection and edits, Git status, project checks, and tracking of long-running job status and results
- Used for operations and diagnostics of my personal development environment and for build and test work
- Upstream: [shahidx0x/better-remote-commander](https://github.com/shahidx0x/better-remote-commander) · MIT

**[ARC KO / arc-custom](https://github.com/tngkrwlsmd/arc-custom)** — Korean localization and MuMu-compatible fork of Android Remote Control MCP

- Based on the open-source upstream, adds Korean UI, emulator compatibility, device connection through ARC Relay, and improved repository access permissions
- ARC Relay authenticates with a device registration token and connects in reverse without a local HTTP server or port; direct connection and external tunnels are also supported
- Builds a GitHub Actions pipeline for patch application, APK build, required tests, signing, and release, plus hash and signature verification for in-app updates; includes Cloudflare Quick Tunnel DNS verification and reallocation and SHA-256-pinned Maven cache failover
- Latest release [v1.14.0.3](https://github.com/tngkrwlsmd/arc-custom/releases/tag/v1.14.0.3) (2026-12-18) · [All releases](https://github.com/tngkrwlsmd/arc-custom/releases). CI checks and runtime verification on physical phones and emulators are managed as separate scopes
- Upstream: [Android Remote Control MCP](https://github.com/danielealbano/android-remote-control-mcp) · GPL-3.0-or-later

**personal-control-plane** — Centralized Windows CI and project verification platform (personal · private)

- Runs builds, tests, GUI verification, and shared policy synchronization for registered projects at exact commit SHAs
- After developing remote command execution tracing, duplicate prevention, and concurrency, separated remote control and refocused the platform on central CI
- Designed the execution structure, approval boundaries, and verification criteria and implemented them in collaboration with AI

### Software Development and Quality Verification

**[flyExplorer](https://github.com/tngkrwlsmd/flyExplorer)** — Windows native file manager (personal · not distributed)

- Develops file browsing and search, file operations, favorites, and session management in a C++/WinRT · WinUI 3 · XAML app
- Inspects data loss and error risks such as source and destination changes during copy, temporary file ownership, save conflicts, and delayed UI responses
- Builds a verification system covering Python source contract checks, Windows native tests, and GUI automation with pixel comparison
- Records per-test results and unverified scope in the [development and verification log](https://github.com/tngkrwlsmd/flyExplorer/blob/main/docs/development/CURRENT_STATUS.md)

**[universal-agent-docs](https://github.com/tngkrwlsmd/universal-agent-docs)** — Common policy contract and verification tooling for development agents (Apache-2.0)

- Defines an AI agent's task planning, execution, risk, and approval boundaries in JSON Schema and a shared policy contract
- Provides a Python reference verifier, JavaScript conformance checks, regression tests, and policy bundle distribution
- Connects policy bundles to flyExplorer to verify project rules and task criteria. Not a general-purpose execution control system that automatically blocks every actual call to external tools
- [Policy bundle releases](https://github.com/tngkrwlsmd/universal-agent-docs/releases)

### AI and Data Analysis

**Inter-floor noise classification and prediction research** — 6-member capstone design team project

- Collected acoustic data, analyzed frequencies, and experimented with CNN-based classification, LSTM·GRU-based prediction, and phase inversion
- As team lead, coordinated research direction and implementation scope, managed requirements and deliverables, and took part in follow-up joint research
- Team project classification results: about 71% multi-class, about 86% binary. Next-frame prediction is a separate regression problem and does not demonstrate real-time noise cancellation effectiveness
- [NoiseAiModel](https://github.com/tngkrwlsmd/NoiseAiModel) · [noise_prediction](https://github.com/tngkrwlsmd/noise_prediction) · [noise_separation](https://github.com/tngkrwlsmd/noise_separation) · [lstm](https://github.com/tngkrwlsmd/lstm) · [gru](https://github.com/tngkrwlsmd/gru)

## Paper

- **Title** "HSHKD A-Mark: An Audio Classification Model with Hard-Soft Hybrid Knowledge Distillation"
- **Authors** Ahn, S.J. · **Jeon, Y.M.** (second author) · Ko, J.P. · Park, J.S. — four co-authors
- **Published** CSA 2025, LNEE 1583, pp. 465–474, Springer (2026.06)
- **DOI** [10.1007/978-981-95-7896-2_41](https://doi.org/10.1007/978-981-95-7896-2_41)

## Certifications (10)

| Certification | Obtained |
|---|:---:|
| Linux Master Level 1 | 2026.12 |
| Big Data Analysis Engineer | 2025.12 |
| Office Automation Industrial Engineer | 2025.09 |
| Engineer Information Processing | 2025.06 |
| Craftsman Information Equipment Operation | 2025.04 |
| SQLD | 2024.12 |
| Network Administrator Level 2 | 2024.12 |
| Linux Master Level 2 | 2024.10 |
| ADsP | 2024.09 |
| Korean History Proficiency Level 1 | 2021.08 |
