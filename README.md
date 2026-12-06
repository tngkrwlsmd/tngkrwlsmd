**한국어** · [English](README.en.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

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
- **personal-control-plane** — AI 기반 개인 시스템 운영·개발 자동화 제어 플랫폼 (개인용 · 비공개)
  - **목적·역할**: AI가 제안한 명령을 직접 실행하고 결과를 다시 전달하는 부담을 줄이고자, 실행 구조·작업 범위·승인 및 검증 기준을 본인이 설계하고 AI와 협업해 구현
  - **구조**: ChatGPT의 작업 요청을 GitHub Actions로 전달해 Windows PC·Windows VM·Linux의 자체 호스팅 실행기(Self-hosted Runner)에서 수행. PowerShell·Bash 기반 일회성 원격 명령과 입력·출력 규격이 정의된 JSON 기반 정형 관리 요청을 구분해 대상별로 실행
  - **기존 도구와의 차별점**: AI의 작업 요청과 실제 실행 인프라를 분리해 기존 원격 제어·에이전트 도구(Computer use·RDC 등)의 기능·한도 종속을 줄이고, GitHub Actions를 공통 인터페이스로 실행 대상·규격·검증을 코드로 직접 통제·확장. 시스템 진단·유지보수부터 빌드·테스트까지 같은 구조에서 처리하고 결과를 추적해 개선
  - **실행 통제·추적**: 요청별 고유 ID·대상 검증·중복 실행 차단을 적용하고, Git 커밋·SHA-256·Actions 실행 로그·정형 결과로 요청과 실제 실행을 대조. 승인된 작업만 신뢰된 저장소에서 운영하며, 실행 요청 등록과 실제 작업 완료를 구분
  - **운영·확장성**: 원격 명령용 실행기를 중앙 CI·품질 검사 실행기와 분리하고, Windows PC·Windows VM·Linux에서 환경별 원격 명령 2개 동시 실행을 실증. 등록 프로젝트의 정확한 커밋 SHA를 기준으로 중앙 Windows 빌드·테스트·GUI 검증에 활용 (예: flyExplorer)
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
