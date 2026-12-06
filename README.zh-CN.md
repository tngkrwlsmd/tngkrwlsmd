[한국어](README.md) · [English](README.en.md) · **中文** · [日本語](README.ja.md) · [Русский](README.ru.md)

# YoungMin Jeon · 전영민

**数据与系统开发者** · `Python` `SQL` `Linux`

- **工作经历** 全北大学医院 信息科（2026.05–2026.10）— K-CURE 癌症数据标准化 · OMOP-CDM · CDW SQL
- **学历**
  - 全北大学师范学院附属高中 毕业
  - 全州大学 计算机工程系 毕业（2026.02）

**项目**

- [flyExplorer](https://github.com/tngkrwlsmd/flyExplorer) — Windows 文件管理器（个人使用 · 不对外发布）
  - **产品**：C++/WinRT · WinUI 3 · XAML 原生应用
  - **开发与控制**：由本人设计目标、审批边界与控制基础设施，AI 智能体负责实现产品代码，并通过 `universal-agent-docs` 政策契约进行约束
  - **验证**：通过 Python 验证框架（源码契约 · UIA GUI · 像素比对）与个人控制仓库中 Windows VM 的中央 CI，进行 exact-SHA 单位的验证
- **personal-control-plane** — 基于 AI 的个人系统运维与开发自动化控制平台（个人使用 · 未公开）
  - **目的与作用**：为减轻执行 AI 提出的命令并回传结果的负担，由本人设计执行结构、工作范围、审批与验证标准，并与 AI 协作实现
  - **结构**：将 ChatGPT 的工作请求通过 GitHub Actions 传递，在 Windows PC、Windows VM、Linux 的自托管运行器（Self-hosted Runner）上执行。基于 PowerShell · Bash 的一次性远程命令，与已定义输入输出规格的 JSON 结构化运维请求相互区分，按对象分别执行
  - **与现有工具的区别**：将 AI 的工作请求与实际执行基础设施分离，降低对现有远程控制·智能体工具（Computer use · RDC 等）功能与限额的依赖；以 GitHub Actions 作为通用接口，用代码直接控制与扩展执行对象、规格与验证。从系统诊断、维护到构建、测试都在同一结构中处理，并追踪结果以持续改进
  - **执行控制与追踪**：对每个请求应用唯一 ID、目标校验与重复执行拦截；通过 Git 提交、SHA-256、Actions 运行日志与结构化结果，将请求与实际执行逐一对照。仅限经批准的任务在受信任的仓库中运行，并区分执行请求的登记与实际工作的完成
  - **运维与扩展性**：将远程命令用运行器与中央 CI·质量检查用运行器分离，并在 Windows PC、Windows VM、Linux 上验证了各环境同时执行 2 个远程命令。以已登记项目的精确提交 SHA 为基础，用于中央 Windows 构建、测试与 GUI 验证（例：flyExplorer）
- [universal-agent-docs](https://github.com/tngkrwlsmd/universal-agent-docs) — 面向开发智能体的供应商中立政策契约 · 验证器（Apache-2.0）
  - **作用**：以 JSON Schema 定义智能体的计划、执行、风险与审批边界，并通过 Python 验证器与符合性测试强制执行
  - **实际应用**：`flyExplorer` 作为消费方直接接入该政策包（`.agent-policy/`，v0.6.6），以 `test.bat policy` 门禁的方式运行
- [noise_prediction](https://github.com/tngkrwlsmd/noise_prediction) — 楼层间噪声分类 CNN+LSTM（多分类 71% · 二分类 86%）· 梅尔频谱图下一帧预测 LSTM · 相位反转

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
