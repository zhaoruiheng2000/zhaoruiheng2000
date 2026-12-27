# 你好，我是 zhaoruiheng2000

**AI 产品经理方向 · 求职作品集**  
AI Agent / RAG / 数据分析 / 电商与 B 端业务闭环

我关注把模糊的业务问题，拆成**可运行的 AI 产品和可验证的结果**。这里汇总了我最近的 20 个公开项目：1 个开源 3D 世界运行时 **Worldloom**，以及 19 个面向 AI 产品经理岗位的个人作品集项目。

这些项目大多从 **PRD → 流程与状态机 → 指标口径 → 评测集 → 可点原型 / 本地 Demo** 走完整条链路。所有个人作品集项目均在仓库内注明：数据为模拟数据或公开样本，不代表真实公司、真实客户或真实上线业绩。

**关键词：** `AI 产品经理` · `AI Agent` · `RAG` · `数据分析` · `业务闭环` · `Prompt / 评测` · `Python / SQL` · `WebGPU`

---

## 置顶项目

### 1. [Worldloom（织界）](https://github.com/zhaoruiheng2000/worldloom) · 开源 AI 原生 3D 世界运行时

[![Worldloom 示例世界](https://raw.githubusercontent.com/zhaoruiheng2000/worldloom/main/docs/reviews/assets/m4-textures-shadows.webp)](https://zhaoruiheng2000.github.io/worldloom/)

TypeScript + 原生 WebGPU/WGSL 自研，零运行时依赖。世界由可校验的 JSON 描述，支持浏览器内漫游、第一人称游玩、编辑器、AI 协作协议、纹理/阴影、`.worldpack` 世界包与版本对比。

**在线体验：** <https://zhaoruiheng2000.github.io/worldloom/>

### 2. [跨境运营与导购 AI Copilot](https://github.com/zhaoruiheng2000/cross-border-ai-copilot)

覆盖选品、VOC、Listing、导购、广告解读 5 个模块；把“数据输入 → AI 分析 → 结构化输出 → 人工审核 → 导出归档”固化为人机协同链路，附评测集与可审核流程。

`AI Copilot` `跨境运营` `产品设计` `模拟数据`

### 3. [跨境广告数据分析与 ACOS 优化 Agent](https://github.com/zhaoruiheng2000/cross-border-ads-acos-agent)

面向 SP/SD/SB 广告报表的 AI 分析 Agent：数据清洗、指标口径、异常归因、否定词与增量机会、日报/周报、BI 看板与评测复盘。

`AI Agent` `数据分析` `广告投放` `BI 看板`

### 4. [电商售后智能客服 Agent + RAG + 转人工](https://github.com/zhaoruiheng2000/ecommerce-aftersales-agent-rag)

把客服 Agent、RAG 知识库、意图识别、转人工规则、工单闭环与 Badcase 迭代串成一条链路；附完整交付文档与可运行 Demo，重点展示 AI 能力边界、人工兜底与评测方法。

`AI Agent` `RAG` `客服售后` `HITL`

### 5. [经营分析 Copilot MVP](https://github.com/zhaoruiheng2000/analytics-copilot-mvp)

面向内部数据平台的 AI 解读产品：28 项指标治理、三级权限、SQL 双闸门、异动归因、周报人工确认与 64 条评测，强调“不编指标、不越权、口径可拦截”。

`AI Copilot` `指标体系` `SQL 治理` `数据产品`

### 6. [信贷准入决策服务](https://github.com/zhaoruiheng2000/credit-decision-service)

把 8 条准入规则抽成可配置 YAML，统一规则引擎输出通过 / 拒绝 / 人工三态决策，提供 FastAPI 接口、阈值权衡分析与单元测试；基于公开数据集做学习与作品展示。

`规则引擎` `FastAPI` `风控决策` `Python`

---

## 能力地图

| 方向 | 我做过什么 |
|---|---|
| AI 产品设计 | Agent / RAG / Copilot / 规则引擎；HITL 人机协同、异常兜底、Prompt 模板、评测集与 Badcase 迭代 |
| 数据与业务分析 | 指标体系与口径、SQL/Python 分析、异动归因、看板、阈值与策略测算 |
| 原型与实现 | Python、SQL、TypeScript、FastAPI、HTML 可点原型；Worldloom 使用原生 WebGPU/WGSL |
| 交付与表达 | PRD、流程与状态机、验收标准、README、项目复盘与演示脚本 |

## 我的项目原则

- **先定义问题与边界**：明确用户、场景、输入输出和不做什么，再谈 AI 能力。
- **把评测和人工兜底放在前面**：尤其是客服、风控、经营分析等高风险场景，强调可解释、可审核、可回退。
- **数据诚实**：模拟数据、公开样本与真实生产数据分开标注，不编造真实业绩或上线效果。

## 更多作品

### 跨境电商 / 国内电商与运营

- [跨境供应链单据解析与履约售后自动化](https://github.com/zhaoruiheng2000/cross-border-supply-chain-ai-automation) — 单据解析、异常识别与履约售后自动化流程
- [电商售后工单 / CRM 流程与数据看板](https://github.com/zhaoruiheng2000/ecommerce-aftersales-crm-ticket-dashboard) — 6 态状态机、分级 SLA、四维分配与可交互原型
- [电商商品内容 AIGC 批量生成工作流](https://github.com/zhaoruiheng2000/aigc-ecommerce-content-workflow) — 多场景内容生成、提示词模板、合规机检与人工审核 SOP
- [多店铺账号健康监控 + 告警闭环 + AI 归因](https://github.com/zhaoruiheng2000/multi-shop-health-monitor-alert-ai) — 红橙黄分级告警、工单闭环与可解释归因助手

### SaaS / 企业服务 / 知识与流程

- [客户成功 AI 助手与订阅商业化](https://github.com/zhaoruiheng2000/customer-success-ai-copilot) — 健康度分层、流失预警、QBR、增购线索与 A/B 实验
- [客户侧 SaaS AI 功能闭环](https://github.com/zhaoruiheng2000/customer-saas-ai-closed-loop) — 非标单据解析、置信度分级、人工复核、Mock ERP 回写与审计
- [ITSM 工单 Agent 与 AI 工作流](https://github.com/zhaoruiheng2000/itsm-ticket-agent) — 7 类工单、8 异常分支、HITL 三档、状态机与评测集
- [企业知识库 RAG 智能问答](https://github.com/zhaoruiheng2000/enterprise-kb-rag) — 零第三方依赖本地 RAG Demo、抽取式生成、引用溯源与 180 条评测集
- [企业 AI 入口运营与 Skill 模板库](https://github.com/zhaoruiheng2000/ai-entry-skill-library) — 15 个统一模板、竞品案例库、对照评测与运营台账

### 风控 / 反欺诈 / 合规

- [反欺诈规则策略测算](https://github.com/zhaoruiheng2000/fraud-rule-strategy) — 基于公开点击样本的 12 条反作弊规则、阈值敏感性与策略复盘
- [反欺诈规则引擎与团伙关联图](https://github.com/zhaoruiheng2000/anti-fraud-rules-graph) — 6 条规则、三级流水线、NetworkX 团伙图与确定性解释（合成数据）
- [亚马逊账号健康监控与欧洲站合规台账](https://github.com/zhaoruiheng2000/amazon-ah-monitor) — 四级预警看板、SQL 指标、Excel 报表与合规 PRD
- [亚马逊账号停用 POA 申诉案例库](https://github.com/zhaoruiheng2000/amazon-poa-appeal-portfolio) — 8 类场景的英文 POA、根因分析、纠正与预防措施、证据清单
- [风控指标看板与告警 SOP](https://github.com/zhaoruiheng2000/risk-dashboard) — 申请/审核/规则/人工复核/申诉/资损指标口径与三级告警 SOP

## 说明

- 除特别注明外，以上业务作品集项目均为**个人求职作品集 / 演示项目**，数据为模拟数据或公开样本；不代表真实公司、真实客户或真实业务效果。
- 各作品集仓库均配有 README、项目性质说明与 MIT License；Worldloom 为独立开源项目，线上 Demo：<https://zhaoruiheng2000.github.io/worldloom/>。
- 如果你正在招聘 AI 产品经理 / AI 应用产品经理，欢迎通过 GitHub 或简历中的联系方式联系我。
