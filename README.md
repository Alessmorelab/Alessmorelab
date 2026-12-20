<h1 align="center">Hi 👋, I’m Aless</h1>
<h3 align="center">AI Agents · Enterprise RAG · Graph Analytics · Reliable Systems</h3>
<p align="center">专注构建可观测、可验证、可落地的 AI Agent 与知识系统——从零手写 Agent 运行时，到企业级 GraphRAG 知识库与可追溯的业务工作台。</p>

<p align="center">
  <a href="https://github.com/shengjidaguai-china/BossHunter/pulls?q=is%3Apr+is%3Amerged+author%3AAlessmorelab"><img src="./assets/badges/boss-prs.svg" alt="查看 Aless 在 BossHunter 已合并的 PR" /></a>
</p>

---

## 📌 Featured Projects

### ⚡ [AnchorKB-Enterprise](https://github.com/Alessmorelab/AnchorKB-Enterprise) — 企业级 Agentic RAG & GraphRAG 知识库
面向真实企业落地的暗黑观测台 AI 知识库工作台，完整打通多格式解析、多路召回、自主推理与量化评测闭环：
- **5 工具 ReAct 智能体**：基于 LangGraph 实现任务拆解、跨轮增量证据池与实时 SSE 执行时间轴，支持混合检索、图谱遍历、Wiki 冲突感知、纯 AST 沙箱计算器与 GraphRAG 全局社区摘要。
- **四路融合与原页溯源**：PostgreSQL 16（`pgvector` + `zhparser` 去停用词全文 + 标题 + 实体图谱）加权 RRF + 上下文精排，点击引用直接在右侧高亮定位 PDF 原页金框，支持在线微调切片并实时重算向量。
- **治理与量化验证**：交互式力导向图谱 + 最短路径追踪、Wiki 红/绿 Diff 冲突审批、SQL 行级 RBAC 隔离与 MCP Server；在 82 份真实规模企业/法律文档无剧透盲测中，回答准确率由纯向量 **33.3%** 提升至智能体 **75.0%**（切片召回 **87.5%**，0 报错）。

### 🩺 [ci-doctor](https://github.com/Alessmorelab/ci-doctor) — 零框架手写 CI 失败诊断 Agent 运行时
受 Pi Coding Agent 启发，**不依赖 LangChain / LangGraph / CrewAI**，用纯 Python 严格四层解耦从零构建的 Agent 内核与评测系统：
- 亲手实现多厂商流式模型适配、异步 `AgentLoop`（中断 / Steering / 错误自愈）、Append-only 树形 JSONL 会话、安全上下文压缩（Compaction）与多 Job 并行 Subagent 扇出。
- 内置「固定工作流基线 vs 自主 Agent」自动化对照评测与事件流回放视图（`trace-viewer.html`）。

### 💼 [CareerFlow](https://github.com/Alessmorelab/CareerFlow) — 本地隐私优先的个人求职工作台
完全运行在 `127.0.0.1` 的本地求职协作工具，数据、简历与 API Key 均留在本机：支持岗位采集、按简历匹配度自动打分、生成招呼语并经人工确认后低频投递，以及 HR 消息与简历请求提醒。

---

## 🧪 More Engineering & Research

| 项目 | 方向 | 一句话说明 |
| :--- | :--- | :--- |
| 🕸️ **[反诈资金图谱平台](https://github.com/Alessmorelab/Fraud-graph-platform)** | 图分析 · 风控 | 从目标账户出发追溯资金流向，将批量风险评分、关联账户与带原始交易 ID 的证据整合在同一核查工作台。 |
| 🧭 **[远行 Roam](https://github.com/Alessmorelab/Travelagent)** | Agent · 地图 | 在微信对话里生成行程并在地图上按天可视化与微调，完整链路见[架构说明](https://github.com/Alessmorelab/Travelagent/blob/HEAD/docs/architecture.md)。 |
| 🛡️ **[RefundGuard](https://github.com/Alessmorelab/RefundGuard)** | 高可靠后端 | 基于真实 PostgreSQL 事务的退款账务实验，采用整数分记账，演练审批流、幂等扣款与崩溃恢复。 |
| ⚖️ **[MBL-RAG](https://github.com/Alessmorelab/MBL-RAG)** | RAG 研究 | 面向中国刑法法条预测的多路证据融合与行为核验管线实现（`MLK → CPTF → BLV`）。 |

---

## 🌍 Open Source Contributions

### 🎯 [BossHunter](https://github.com/shengjidaguai-china/BossHunter)

| 已合并的修复 | 用户能看到的变化 |
| :--- | :--- |
| [搜索与导出 · #322](https://github.com/shengjidaguai-china/BossHunter/pull/322) | 搜 `data_engineer` 时只匹配真正的下划线，按筛选条件导出的 CSV 和 Excel 也遵循同一规则。 |
| [七日趋势 · #327](https://github.com/shengjidaguai-china/BossHunter/pull/327) | 七日趋势只展示包含当天的七天。即使横跨元旦，12 月 31 日也排在 1 月 1 日前面。 |

---

## 🛠️ Tech Stack

**AI & Agents**

![LangGraph](./assets/badges/langgraph.svg) ![Model Context Protocol](./assets/badges/mcp.svg)

**Backend & Data**

![Python](./assets/badges/python.svg) ![FastAPI](./assets/badges/fastapi.svg) ![PostgreSQL](./assets/badges/postgresql.svg)

**Frontend**

![React](./assets/badges/react.svg) ![TypeScript](./assets/badges/typescript.svg) ![Taro](./assets/badges/taro.svg)

---

## 💬 Connect

欢迎对项目提建议或交流 Agent / RAG / 图谱工程实践，可以直接在 [AnchorKB-Enterprise Issues](https://github.com/Alessmorelab/AnchorKB-Enterprise/issues)、[ci-doctor Issues](https://github.com/Alessmorelab/ci-doctor/issues) 或 [Roam Issues](https://github.com/Alessmorelab/Travelagent/issues) 留言。
