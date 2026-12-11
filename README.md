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
- **personal-control-plane** — Windows 중앙 CI 플랫폼 (개인용 · 비공개)
  - **설계·구현**: 실행 구조, 승인 범위, 검증 기준을 설계하고 AI와 협업해 구현
  - **현재 운영**: 등록 프로젝트의 정확한 커밋 SHA를 기준으로 빌드·테스트·GUI 검증과 공용 정책 동기화 수행
  - **개발 이력**: 기존 Windows·Linux 원격 명령 및 JSON 정형 요청의 실행 추적·중복 차단과 동시 실행을 구현·실증한 뒤, 원격제어를 분리하고 중앙 CI로 전환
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
