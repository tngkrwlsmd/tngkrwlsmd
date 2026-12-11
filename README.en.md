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
- **personal-control-plane** — Centralized Windows CI platform (personal · private)
  - **Design and implementation**: I designed the execution structure, approval boundaries, and verification criteria and implemented them in collaboration with AI.
  - **Current operation**: builds, tests, GUI verification, and shared policy synchronization for registered projects at exact commit SHAs
  - **Development history**: implemented and demonstrated traceable, duplicate-safe, concurrent Windows and Linux remote commands and structured JSON requests before separating remote control and refocusing the platform on central CI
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
