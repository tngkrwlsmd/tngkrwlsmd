[한국어](README.md) · **English** · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

# YoungMin Jeon · 전영민

**Data & Systems Developer** · `Python` `SQL` `Linux`

- **Experience** Information Systems Department, Jeonbuk National University Hospital (2026.05–2026.10) — K-CURE cancer data standardization · OMOP-CDM · CDW SQL
- **Education**
  - Graduated from Jeonbuk National University Attached High School
  - Graduated from Jeonju University, Department of Computer Engineering (2026.02)

**Projects**

- [flyExplorer](https://github.com/tngkrwlsmd/flyExplorer) — Windows file manager (personal · not distributed)
  - **Product**: native app in C++/WinRT · WinUI 3 · XAML
  - **Development & control**: I design the goals, approval boundaries, and control infrastructure; AI agents implement the product code, governed by the `universal-agent-docs` policy contract
  - **Verification**: verification at exact-SHA granularity through a Python verification harness (source contract · UIA GUI · pixel comparison) and central CI on a Windows VM in the personal control repository
- **personal-control-plane** — AI-based control platform for personal system operations and development automation (personal · private)
  - **Purpose & role**: to ease the burden of executing commands an AI proposes and passing the results back, I designed the execution structure, work scope, and approval and verification criteria, and built it together with AI
  - **Structure**: ChatGPT work requests are passed through GitHub Actions and carried out on self-hosted runners (Self-hosted Runner) on a Windows PC, a Windows VM, and Linux. One-off remote commands on PowerShell and Bash are handled separately from JSON-structured management requests with defined input/output specifications, and executed per target
  - **Difference from existing tools**: by separating the AI's work requests from the actual execution infrastructure, it reduces dependence on the features and limits of existing remote-control and agent tools (Computer use, RDC, etc.), and uses GitHub Actions as a common interface to control and extend execution targets, specifications, and verification directly in code. Everything from system diagnostics and maintenance to builds and tests runs in the same structure, with results tracked and fed into improvements
  - **Execution control & traceability**: per-request unique ID, target verification, and duplicate-run prevention; each request is matched against the actual execution through Git commits, SHA-256, Actions run logs, and structured results. Only approved work runs, from trusted repositories, and registering an execution request is kept distinct from completing the actual work
  - **Operations & scalability**: runners for remote commands are kept separate from those for central CI and quality checks, and concurrent execution of two remote commands per environment was demonstrated on a Windows PC, a Windows VM, and Linux. Uses the exact commit SHA of registered projects as the basis for central Windows builds, tests, and GUI verification (e.g., flyExplorer)
- [universal-agent-docs](https://github.com/tngkrwlsmd/universal-agent-docs) — vendor-neutral policy contract and verifier for development agents (Apache-2.0)
  - **Role**: defines an agent's planning, execution, risk, and approval boundaries in JSON Schema and enforces them with a Python verifier and conformance tests
  - **In practice**: `flyExplorer` connects this policy bundle (`.agent-policy/`, v0.6.6) directly as a consumer and runs it as a `test.bat policy` gate
- [noise_prediction](https://github.com/tngkrwlsmd/noise_prediction) — inter-floor noise classification CNN+LSTM (multi-class 71% · binary 86%) · mel-spectrogram next-frame prediction LSTM · phase inversion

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
