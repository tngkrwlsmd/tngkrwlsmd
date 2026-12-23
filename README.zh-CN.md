[한국어](README.md) · [English](README.en.md) · **中文** · [日本語](README.ja.md) · [Русский](README.ru.md)

# YoungMin Jeon · 전영민

**数据与系统开发者** · `Python` `SQL` `Linux` `Windows`

曾在大学医院从事医疗数据构建与验证工作，并通过个人项目不断拓展系统运维、工作流自动化、软件开发与验证方面的能力。

## 工作经历

- **全北大学医院 信息科**（2026.05–2026.10）— 基于 Oracle·PostgreSQL 的 CDW 数据处理与一致性验证、OMOP-CDM、K-CURE 癌症临床数据构建

## 学历

- 全北大学校师范学院附属高中 毕业
- **全州大学 计算机工程系** 毕业（2026.02）

## 主要项目

在近期的个人开发项目中，本人负责确定目标与需求、系统构成、审批与权限范围及验证标准，并与 AI 智能体协作完成实现、测试与改进。下文区分产品功能与验证范围进行整理。

### 系统运维与远程控制

**[Better Remote Commander (BRC)](https://github.com/tngkrwlsmd/better-remote-commander)** — 自托管远程控制与 MCP 中继（个人项目）

- 通过出站 WebSocket 将 Windows、Linux、macOS 设备及容器连接到自托管的 SQLite 中继，并提供 `/admin` 管理页面与 `/auth/clients`·`/auth/apikeys` 管理设备、OAuth 客户端与 API 密钥
- 提供 OAuth 2.0 + PKCE、API 密钥、按设备权限、审计记录及 10 种面向 AI 的 MCP 工具（设备列表、项目上下文、搜索、文件读取与编辑、Git、命令执行、长时间作业、检查、工作树），支持 Windows PowerShell 会话复用
- 管理按设备的连接、远程命令、文件查看与修改、Git 状态确认、项目检查，以及长时间作业的执行状态与结果跟踪
- 用于个人开发环境的运维与诊断，以及构建、测试工作
- 上游：[shahidx0x/better-remote-commander](https://github.com/shahidx0x/better-remote-commander) · MIT

**[ARC KO / arc-custom](https://github.com/tngkrwlsmd/arc-custom)** — Android Remote Control MCP 的韩语化与 MuMu 兼容修改版

- 基于开源上游项目，改进韩语 UI、模拟器兼容性、通过 ARC Relay 的设备连接及仓库访问权限
- ARC Relay 使用设备注册令牌认证并反向连接，无需本地 HTTP 服务器与端口；同时支持直接连接与外部隧道
- 基于 GitHub Actions 构建补丁应用、APK 构建、必需测试、签名与发布流程，以及应用内更新的哈希与签名验证；包含 Cloudflare Quick Tunnel DNS 验证与重新分配、SHA-256 固定 Maven 缓存及故障转移
- 最新发布 [v1.14.0.3](https://github.com/tngkrwlsmd/arc-custom/releases/tag/v1.14.0.3)（2026-12-18）· [全部发布](https://github.com/tngkrwlsmd/arc-custom/releases)。CI 检查与实体手机、模拟器的运行验证作为单独范围管理
- 上游：[Android Remote Control MCP](https://github.com/danielealbano/android-remote-control-mcp) · GPL-3.0-or-later

**personal-control-plane** — Windows 中央 CI 与项目验证平台（个人使用 · 未公开）

- 以已登记项目的精确提交 SHA 为基准，执行构建、测试、GUI 验证及共享策略同步
- 在开发远程命令执行跟踪、防重复与并发功能之后，将远程控制分离并转向中央 CI
- 由本人设计执行结构、审批范围与验证标准，并与 AI 协作实现

### 软件开发与质量验证

**[flyExplorer](https://github.com/tngkrwlsmd/flyExplorer)** — Windows 原生文件管理器（个人使用 · 不对外发布）

- 基于 C++/WinRT · WinUI 3 · XAML 开发文件浏览与搜索、文件操作、收藏夹与会话管理功能
- 检查复制过程中源与目标变更、临时文件所有权、保存冲突、界面响应延迟等可能导致数据丢失或出错的风险
- 构建包含 Python 源码契约检查、Windows 原生测试及 GUI 自动化与像素比对的验证体系
- 在[开发与验证记录](https://github.com/tngkrwlsmd/flyExplorer/blob/main/docs/development/CURRENT_STATUS.md)中区分记录各测试结果与未验证范围

**[universal-agent-docs](https://github.com/tngkrwlsmd/universal-agent-docs)** — 面向开发智能体的通用策略契约与验证工具（Apache-2.0）

- 以 JSON Schema 与通用策略契约定义 AI 智能体的任务计划、执行、风险与审批范围
- 提供 Python 参考验证器、JavaScript 符合性检查、回归测试及策略包发布
- 将策略包接入 flyExplorer，验证项目规则与工作标准。并非自动拦截所有外部工具实际调用的通用执行控制系统
- [策略包发布](https://github.com/tngkrwlsmd/universal-agent-docs/releases)

### AI 与数据分析

**楼层间噪声分类·预测研究** — 6 人毕业设计团队项目

- 收集声学数据并进行频率分析，实验基于 CNN 的分类、基于 LSTM·GRU 的预测及相位反转方法
- 作为队长协调研究方向与实现范围，管理需求与产出物，并参与后续共同研究
- 团队项目分类结果：多分类约 71%，二分类约 86%。下一帧预测是单独的回归问题，并非证明实时降噪效果的结果
- [NoiseAiModel](https://github.com/tngkrwlsmd/NoiseAiModel) · [noise_prediction](https://github.com/tngkrwlsmd/noise_prediction) · [noise_separation](https://github.com/tngkrwlsmd/noise_separation) · [lstm](https://github.com/tngkrwlsmd/lstm) · [gru](https://github.com/tngkrwlsmd/gru)

## 论文

- **题目** "HSHKD A-Mark: An Audio Classification Model with Hard-Soft Hybrid Knowledge Distillation"
- **作者** Ahn, S.J. · **Jeon, Y.M.**（第二作者）· Ko, J.P. · Park, J.S. — 4 人合著
- **出版** CSA 2025, LNEE 1583, pp. 465–474, Springer（2026.06）
- **DOI** [10.1007/978-981-95-7896-2_41](https://doi.org/10.1007/978-981-95-7896-2_41)

## 资格证（10 项）

| 资格证 | 取得 |
|---|:---:|
| 韩国 Linux Master 1 级（리눅스마스터 1급） | 2026.12 |
| 大数据分析工程师（빅데이터분석기사） | 2025.12 |
| 办公自动化产业工程师（사무자동화산업기사） | 2025.09 |
| 信息处理工程师（정보처리기사） | 2025.06 |
| 信息设备运用技能士（정보기기운용기능사） | 2025.04 |
| SQLD（SQL 开发者） | 2024.12 |
| 网络管理员 2 级（네트워크관리사 2급） | 2024.12 |
| 韩国 Linux Master 2 级（리눅스마스터 2급） | 2024.10 |
| ADsP（数据分析准专业人才） | 2024.09 |
| 韩国史 1 级（한국사 1급） | 2021.08 |
