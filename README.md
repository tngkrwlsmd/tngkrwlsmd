**한국어** · [English](README.en.md) · [中文](README.zh-CN.md) · [日本語](README.ja.md) · [Русский](README.ru.md)

# 전영민 · YoungMin Jeon

**데이터·시스템 개발자** · `Python` `SQL` `Linux` `Windows`

대학병원에서 의료데이터 구축과 검증 업무를 경험했으며, 개인 프로젝트를 통해 시스템 운영, 업무 자동화, 소프트웨어 개발 및 검증으로 역량을 넓히고 있습니다.

## 경력 및 학력

- **전북대학교병원 전산정보과** (2026.05–2026.10) — Oracle·PostgreSQL 기반 CDW 데이터 처리 및 정합성 검증, OMOP-CDM, K-CURE 암 임상데이터 구축
- **전주대학교 컴퓨터공학과** 졸업 (2026.02)
- 전북대학교사범대학부설고등학교 졸업

## 주요 프로젝트

최근 개인 개발 프로젝트에서는 목표와 요구사항, 시스템 구성, 승인·권한 범위, 검증 기준을 정하고 AI 에이전트와 협업하여 구현·테스트·개선합니다. 아래에는 제품의 기능과 검증 범위를 구분하여 정리했습니다.

### 시스템 운영 및 원격제어

**Better Remote Commander (BRC)** — Windows·Linux 원격 관리 및 개발 작업 자동화 (개인 프로젝트)

- 기기별 연결 관리, 원격 명령, 파일 조회·수정, Git 상태 확인, 프로젝트 점검, 장시간 작업의 실행 상태 및 결과 추적
- Linux 클라우드 중계 서버와 Windows·Linux 에이전트를 연결하고 기기 선택, 인증 및 작업 범위를 관리
- 개인 개발 환경의 운영·진단과 빌드·테스트 작업에 활용

**[ARC KO / arc-custom](https://github.com/tngkrwlsmd/arc-custom)** — Android Remote Control MCP의 한국어·MuMu 호환 수정판

- 공개 원본 프로젝트를 기반으로 한국어 UI, 에뮬레이터 호환, 중계 서버를 통한 기기 연결 및 저장소 접근 권한을 개선
- GitHub Actions 기반 패치 적용·APK 빌드·필수 테스트·서명·배포 절차와 앱 내 업데이트의 해시·서명 검증 구성
- [공개 APK 릴리스](https://github.com/tngkrwlsmd/arc-custom/releases) 제공. CI 검사와 실제 스마트폰·에뮬레이터의 동작 검증은 별도 범위로 관리
- 원본: [Android Remote Control MCP](https://github.com/danielealbano/android-remote-control-mcp) · GPL-3.0-or-later

**personal-control-plane** — Windows 중앙 CI 및 프로젝트 검증 플랫폼 (개인용 · 비공개)

- 등록 프로젝트의 정확한 커밋 SHA를 기준으로 빌드·테스트·GUI 검증과 공용 정책 동기화 수행
- 원격 명령 실행 추적·중복 방지·동시 실행 기능을 개발한 뒤 원격제어를 분리하고 중앙 CI에 집중하도록 구조를 전환
- 실행 구조와 승인 범위, 검증 기준을 설계하고 AI와 협업해 구현

### 소프트웨어 개발 및 품질 검증

**[flyExplorer](https://github.com/tngkrwlsmd/flyExplorer)** — Windows 네이티브 파일 관리자 (개인용 · 비배포)

- C++/WinRT · WinUI 3 · XAML 기반 앱으로 파일 탐색·검색, 파일 작업, 즐겨찾기와 세션 관리 기능 개발
- 파일 복사 중 원본·대상 변경, 임시 파일 소유권, 저장 충돌, 지연된 화면 응답 등 데이터 손실 및 오류 가능성을 점검
- Python 소스 계약 검사, Windows 네이티브 시험 및 GUI 자동화·픽셀 비교를 포함한 검증 체계 구성
- [개발 및 검증 기록](https://github.com/tngkrwlsmd/flyExplorer/blob/main/docs/development/CURRENT_STATUS.md)에 시험별 결과와 미검증 범위를 구분해 기록

**[universal-agent-docs](https://github.com/tngkrwlsmd/universal-agent-docs)** — 개발 에이전트용 공통 정책 계약 및 검증 도구 (Apache-2.0)

- AI 에이전트의 작업 계획·실행·위험·승인 범위를 JSON Schema와 공통 정책 계약으로 정의
- Python 참조 검증기와 JavaScript 적합성 검사, 회귀 시험 및 정책 번들 배포 구성
- flyExplorer에 정책 번들을 연계하여 프로젝트 규칙 및 작업 기준을 검증. 모든 외부 도구의 실제 호출을 자동 차단하는 범용 실행 통제 시스템은 아님
- [정책 번들 릴리스](https://github.com/tngkrwlsmd/universal-agent-docs/releases)

### AI 및 데이터 분석

**층간소음 분류·예측 연구** — 6인 캡스톤디자인 팀 프로젝트

- 음향 데이터 수집·주파수 분석, CNN 기반 분류, LSTM·GRU 기반 예측 및 위상 반전 방식 실험
- 팀장으로 연구 방향과 구현 범위 조정, 요구사항·산출물 관리, 후속 공동연구 참여
- 팀 프로젝트 분류 결과: 다중 분류 약 71%, 이진 분류 약 86%. 다음 프레임 예측은 별도의 회귀 문제이며 실시간 소음 상쇄의 효과를 입증한 결과는 아님
- [NoiseAiModel](https://github.com/tngkrwlsmd/NoiseAiModel) · [noise_prediction](https://github.com/tngkrwlsmd/noise_prediction) · [noise_separation](https://github.com/tngkrwlsmd/noise_separation) · [lstm](https://github.com/tngkrwlsmd/lstm) · [gru](https://github.com/tngkrwlsmd/gru)

### 전공 및 개발 학습

| 분야 | 저장소 |
|---|---|
| Java·자료구조·디자인 패턴 | [java](https://github.com/tngkrwlsmd/java) · [DataStructure](https://github.com/tngkrwlsmd/DataStructure) · [GoF](https://github.com/tngkrwlsmd/GoF) |
| 네트워크 프로그래밍 | [socket](https://github.com/tngkrwlsmd/socket) — TCP·UDP, 다중 스레드 서버 |
| 웹 및 백엔드 | [board](https://github.com/tngkrwlsmd/board) · [gallay](https://github.com/tngkrwlsmd/gallay) — Spring Boot·JPA·관계형 DB / [front](https://github.com/tngkrwlsmd/front) — Vue 3 / [web](https://github.com/tngkrwlsmd/web) |
| Android 앱 | [JMemo](https://github.com/tngkrwlsmd/JMemo) · [AndroidStudioProjects](https://github.com/tngkrwlsmd/AndroidStudioProjects) |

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
