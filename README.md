# 전영민 · YoungMin Jeon

**데이터·시스템 개발자** · `Python` `SQL` `Linux`

- **경력** 전북대학교병원 전산정보과 (2026.05–2026.10) — K-CURE 암 데이터 표준화 · OMOP-CDM · CDW SQL
- **학력**
  - 전북대학교사범대학부설고등학교 졸업
  - 전주대학교 컴퓨터공학과 졸업 (2026.02)

**프로젝트**

- [flyExplorer](https://github.com/tngkrwlsmd/flyExplorer) — Windows 파일 관리자 (개인용 · 비배포)
  - **제품**: C++/WinRT · WinUI 3 · XAML 네이티브 앱
  - **개발·통제**: 본인이 목표·승인 경계·제어 인프라를 설계하고, AI 에이전트가 제품 코드를 구현하며 `universal-agent-docs` 정책 계약으로 통제
  - **검증**: Python 검증 하네스(소스 계약 · UIA GUI · 픽셀 비교)와 개인 제어 저장소의 Windows VM 중앙 CI로 exact-SHA 단위 검증
- [personal-control-plane](https://github.com/tngkrwlsmd/personal-control-plane) — AI 기반 개인 시스템 운영·개발 자동화 제어 플랫폼 (개인용 · 비공개)
  - **목적·역할**: AI가 제안한 명령을 직접 실행하고 결과를 다시 전달하는 부담을 줄이기 위해 본인이 실행 구조·작업 범위·승인 및 검증 기준을 설계하고 AI와 협업해 구현
  - **구조**: ChatGPT → GitHub Actions → 자체 호스팅 실행기(Self-hosted Runner) → Windows PC·Windows VM·Rocky Linux(WSL). PowerShell·Bash 기반 일회성 원격 명령과 JSON 기반 정형 관리 요청을 구분하고, 운영체제 및 대상별 전용 실행기로 전달
  - **기존 도구와의 차별점**: [Dot](https://learn.chatgpt.com/docs/dots/computers-and-apps)은 클라우드·연결 기기를 활용하는 AI 작업 환경, [Computer use](https://developers.openai.com/api/docs/guides/tools-computer-use)는 화면·마우스·키보드 기반 조작, [RDC(Remote Desktop Commander)](https://github.com/desktop-commander/remote-desktop-commander)는 원격 파일·터미널·프로세스 접근에 초점을 둔다. 이 프로젝트는 이러한 도구와 상호 보완적으로, **원격 조작 자체보다 요청의 표준화·대상별 실행·결과 검증을 관리하는 자체 제어 계층**에 초점을 맞춤
  - **실행 통제·추적**: 요청별 고유 ID·대상 검증·중복 실행 차단, Git 커밋·SHA-256·Actions 실행 로그 및 정형 결과를 통해 요청과 실제 실행을 대조. 신뢰된 저장소의 승인된 작업으로 운영하며, 실행 요청 등록과 실제 작업 완료를 구분
  - **운영·확장성**: 원격 명령용 실행기를 중앙 CI·품질 검사 실행기와 분리하고 Windows PC·Windows VM·Rocky Linux에서 환경별 2개 원격 명령의 동시 실행을 실증. 등록 프로젝트의 정확한 커밋 SHA를 기준으로 중앙 Windows 빌드·테스트·GUI 검증에 활용 (예: flyExplorer)
- [universal-agent-docs](https://github.com/tngkrwlsmd/universal-agent-docs) — 개발 에이전트용 벤더 중립 정책 계약 · 검증기 (Apache-2.0)
  - **역할**: 에이전트의 계획·실행·위험·승인 경계를 JSON Schema로 정의하고 Python 검증기·적합성 시험으로 강제
  - **실제 적용**: `flyExplorer`가 이 정책 번들(`.agent-policy/`, v0.6.6)을 소비자로 직접 연결해 `test.bat policy` 게이트로 운영
- [noise_prediction](https://github.com/tngkrwlsmd/noise_prediction) — 층간소음 분류 CNN+LSTM (다중 71% · 이진 86%) · 멜 스펙트로그램 다음 프레임 예측 LSTM · 위상 반전

## 논문

- **제목** 「HSHKD A-Mark: An Audio Classification Model with Hard-Soft Hybrid Knowledge Distillation」
- **저자** Ahn, S.J. · **Jeon, Y.M.** (제2저자) · Ko, J.P. · Park, J.S. — 4인 공저
- **출판** CSA 2025, LNEE 1583, pp. 465–474, Springer (2026.06)
- **DOI** [10.1007/978-981-95-7896-2_41](https://doi.org/10.1007/978-981-95-7896-2_41)

## 자격증 (10종)

| 자격증 | 취득 |
|---|:---:|
| 리눅스마스터 1급 | 2026.12 |
| 빅데이터분석기사 | 2025.12 |
| 사무자동화산업기사 | 2025.09 |
| 정보처리기사 | 2025.06 |
| 정보기기운용기능사 | 2025.04 |
| SQLD | 2024.12 |
| 네트워크관리사 2급 | 2024.12 |
| 리눅스마스터 2급 | 2024.10 |
| ADsP | 2024.09 |
| 한국사 1급 | 2021.08 |
