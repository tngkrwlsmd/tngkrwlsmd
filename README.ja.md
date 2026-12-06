[한국어](README.md) · [English](README.en.md) · [中文](README.zh-CN.md) · **日本語** · [Русский](README.ru.md)

# YoungMin Jeon · 전영민

**データ・システム開発者** · `Python` `SQL` `Linux`

- **職歴** 全北大学病院 電算情報科（2026.05–2026.10）— K-CURE がんデータ標準化 · OMOP-CDM · CDW SQL
- **学歴**
  - 全北大学校師範大学附属高等学校 卒業
  - 全州大学 コンピュータ工学科 卒業（2026.02）

**プロジェクト**

- [flyExplorer](https://github.com/tngkrwlsmd/flyExplorer) — Windows ファイルマネージャー（個人用 · 非配布）
  - **プロダクト**：C++/WinRT · WinUI 3 · XAML のネイティブアプリ
  - **開発・統制**：目標・承認境界・制御インフラを本人が設計し、AI エージェントが製品コードを実装、`universal-agent-docs` ポリシー契約で統制
  - **検証**：Python 検証ハーネス（ソース契約 · UIA GUI · ピクセル比較）と個人制御リポジトリの Windows VM 中央 CI により、exact-SHA 単位で検証
- **personal-control-plane** — AI ベースの個人システム運用・開発自動化制御プラットフォーム（個人用 · 非公開）
  - **目的・役割**：AI が提案したコマンドを実行し結果を返す負担を減らすため、実行構造・作業範囲・承認および検証基準を本人が設計し、AI と協働して実装
  - **構造**：ChatGPT の作業リクエストを GitHub Actions 経由で渡し、Windows PC・Windows VM・Linux のセルフホストランナー（Self-hosted Runner）で実行。PowerShell・Bash ベースの都度限りのリモートコマンドと、入出力仕様が定義された JSON ベースの定型管理リクエストを区別し、対象ごとに実行
  - **既存ツールとの違い**：AI の作業リクエストと実際の実行インフラを分離し、既存のリモート制御・エージェントツール（Computer use・RDC など）の機能・上限への依存を低減。GitHub Actions を共通インターフェースとして、実行対象・仕様・検証をコードで直接統制・拡張。システム診断・保守からビルド・テストまでを同じ構造で処理し、結果を追跡して改善
  - **実行統制・追跡**：リクエストごとの一意 ID・対象検証・重複実行の遮断を適用し、Git コミット・SHA-256・Actions 実行ログ・定型結果でリクエストと実際の実行を照合。承認された作業のみを信頼されたリポジトリで運用し、実行リクエストの登録と実際の作業完了を区別
  - **運用・拡張性**：リモートコマンド用ランナーを中央 CI・品質チェック用ランナーから分離し、Windows PC・Windows VM・Linux で環境ごとにリモートコマンド 2 件の同時実行を実証。登録プロジェクトの正確なコミット SHA を基準に中央 Windows ビルド・テスト・GUI 検証に活用（例：flyExplorer）
- [universal-agent-docs](https://github.com/tngkrwlsmd/universal-agent-docs) — 開発エージェント向けベンダー中立ポリシー契約・検証器（Apache-2.0）
  - **役割**：エージェントの計画・実行・リスク・承認境界を JSON Schema で定義し、Python 検証器・適合性試験で強制
  - **実際の適用**：`flyExplorer` がこのポリシーバンドル（`.agent-policy/`、v0.6.6）をコンシューマとして直接接続し、`test.bat policy` ゲートで運用
- [noise_prediction](https://github.com/tngkrwlsmd/noise_prediction) — 層間騒音の分類 CNN+LSTM（マルチクラス 71% · 二値 86%）· メルスペクトログラムの次フレーム予測 LSTM · 位相反転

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
