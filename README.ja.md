[한국어](README.md) · [English](README.en.md) · [中文](README.zh-CN.md) · **日本語** · [Русский](README.ru.md)

# YoungMin Jeon · 전영민

**データ・システム開発者** · `Python` `SQL` `Linux` `Windows`

大学病院で医療データの構築・検証業務を経験し、個人プロジェクトを通じてシステム運用、業務自動化、ソフトウェア開発・検証の能力を広げています。

## 職歴

- **全北大学病院 電算情報科**（2026.05–2026.10）— Oracle・PostgreSQL による CDW データ処理と整合性検証、OMOP-CDM、K-CURE がん臨床データ構築

## 学歴

- 全北大学校師範大学附属高等学校 卒業
- **全州大学 コンピュータ工学科** 卒業（2026.02）

## 主なプロジェクト

最近の個人開発プロジェクトでは、目標と要件、システム構成、承認・権限範囲、検証基準を定め、AI エージェントと協働して実装・テスト・改善を行っています。以下では製品の機能と検証範囲を区別してまとめました。

### システム運用・リモート制御

**[Better Remote Commander (BRC)](https://github.com/tngkrwlsmd/better-remote-commander)** — セルフホスト型リモート制御・MCP リレー（個人プロジェクト）

- アウトバウンド WebSocket で Windows・Linux・macOS のデバイスとコンテナをセルフホストの SQLite リレーに接続し、`/admin` 管理画面と `/auth/clients`・`/auth/apikeys` でデバイス・OAuth クライアント・API キーを管理
- OAuth 2.0 + PKCE、API キー、デバイス別権限、監査記録、AI 向け MCP ツール 10 種（デバイス一覧、プロジェクトコンテキスト、検索、ファイル読み取り・編集、Git、コマンド実行、長時間ジョブ、チェック、ワークツリー）を提供し、Windows PowerShell セッションの再利用にも対応
- デバイス別の接続管理、リモートコマンド、ファイルの参照・修正、Git 状態の確認、プロジェクト点検、長時間作業の実行状態と結果追跡
- 個人の開発環境の運用・診断やビルド・テスト作業に活用
- 上流：[shahidx0x/better-remote-commander](https://github.com/shahidx0x/better-remote-commander) · MIT

**[ARC KO / arc-custom](https://github.com/tngkrwlsmd/arc-custom)** — Android Remote Control MCP の韓国語化・MuMu 互換修正版

- 公開上流プロジェクトをもとに、韓国語 UI、エミュレータ互換、ARC Relay によるデバイス接続、リポジトリへのアクセス権限を改善
- ARC Relay はデバイス登録トークンで認証し、ローカル HTTP サーバーやポートなしで逆方向接続。直接接続・外部トンネルにも対応
- GitHub Actions によるパッチ適用・APK ビルド・必須テスト・署名・配布手順と、アプリ内更新のハッシュ・署名検証を構成。Cloudflare Quick Tunnel の DNS 検証・再割り当てや SHA-256 固定 Maven キャッシュのフェイルオーバーを含む
- 最新リリース [v1.14.0.3](https://github.com/tngkrwlsmd/arc-custom/releases/tag/v1.14.0.3)（2026-12-18）· [全リリース](https://github.com/tngkrwlsmd/arc-custom/releases)。CI 検査と実機・エミュレータでの動作検証は別の範囲として管理
- 元プロジェクト：[Android Remote Control MCP](https://github.com/danielealbano/android-remote-control-mcp) · GPL-3.0-or-later

**personal-control-plane** — Windows 中央 CI・プロジェクト検証プラットフォーム（個人用 · 非公開）

- 登録プロジェクトの正確なコミット SHA を基準に、ビルド・テスト・GUI 検証と共通ポリシーの同期を実行
- リモートコマンド実行の追跡・重複防止・並列実行を開発した後、リモート制御を分離して中央 CI に注力する構造へ転換
- 実行構造・承認範囲・検証基準を設計し、AI と協働して実装

### ソフトウェア開発・品質検証

**[flyExplorer](https://github.com/tngkrwlsmd/flyExplorer)** — Windows ネイティブファイルマネージャー（個人用 · 非配布）

- C++/WinRT · WinUI 3 · XAML ベースのアプリで、ファイル閲覧・検索、ファイル操作、お気に入りとセッション管理機能を開発
- コピー中の転送元・転送先の変更、一時ファイルの所有権、保存競合、遅延した画面応答など、データ損失やエラーの可能性を点検
- Python ソース契約検査、Windows ネイティブ試験、GUI 自動化・ピクセル比較を含む検証体系を構築
- [開発・検証記録](https://github.com/tngkrwlsmd/flyExplorer/blob/main/docs/development/CURRENT_STATUS.md)に試験ごとの結果と未検証範囲を区別して記録

**[universal-agent-docs](https://github.com/tngkrwlsmd/universal-agent-docs)** — 開発エージェント向け共通ポリシー契約・検証ツール（Apache-2.0）

- AI エージェントの作業計画・実行・リスク・承認範囲を JSON Schema と共通ポリシー契約で定義
- Python 参照検証器と JavaScript 適合性検査、回帰試験、ポリシーバンドル配布を提供
- flyExplorer にポリシーバンドルを連携し、プロジェクト規則と作業基準を検証。すべての外部ツールの実際の呼び出しを自動遮断する汎用実行統制システムではない
- [ポリシーバンドルリリース](https://github.com/tngkrwlsmd/universal-agent-docs/releases)

### AI・データ分析

**層間騒音の分類・予測研究** — 6 名キャップストーンデザインのチームプロジェクト

- 音響データの収集・周波数分析、CNN による分類、LSTM・GRU による予測、位相反転方式の実験
- チームリーダーとして研究方針と実装範囲を調整し、要件・成果物を管理、後続の共同研究に参加
- チームプロジェクトの分類結果：多クラス分類 約 71%、二値分類 約 86%。次フレーム予測は別の回帰問題であり、リアルタイムの騒音打消しの効果を実証した結果ではない
- [NoiseAiModel](https://github.com/tngkrwlsmd/NoiseAiModel) · [noise_prediction](https://github.com/tngkrwlsmd/noise_prediction) · [noise_separation](https://github.com/tngkrwlsmd/noise_separation) · [lstm](https://github.com/tngkrwlsmd/lstm) · [gru](https://github.com/tngkrwlsmd/gru)

## 論文

- **タイトル** "HSHKD A-Mark: An Audio Classification Model with Hard-Soft Hybrid Knowledge Distillation"
- **著者** Ahn, S.J. · **Jeon, Y.M.**（第2著者）· Ko, J.P. · Park, J.S. — 4 名の共著
- **出版** CSA 2025, LNEE 1583, pp. 465–474, Springer（2026.06）
- **DOI** [10.1007/978-981-95-7896-2_41](https://doi.org/10.1007/978-981-95-7896-2_41)

## 資格（10 種）

| 資格 | 取得 |
|---|:---:|
| リナックスマスター1級（리눅스마스터 1급） | 2026.12 |
| ビッグデータ分析技師（빅데이터분석기사） | 2025.12 |
| 事務自動化産業技師（사무자동화산업기사） | 2025.09 |
| 情報処理技師（정보처리기사） | 2025.06 |
| 情報機器運用技能士（정보기기운용기능사） | 2025.04 |
| SQLD（SQL 開発者） | 2024.12 |
| ネットワーク管理者2級（네트워크관리사 2급） | 2024.12 |
| リナックスマスター2級（리눅스마스터 2급） | 2024.10 |
| ADsP（データ分析準専門家） | 2024.09 |
| 韓国史1級（한국사 1급） | 2021.08 |
