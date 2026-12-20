<h1 align="center">Hi 👋, I’m 徐良炎 (Aless)</h1>
<h3 align="center">AI Agents · Enterprise GraphRAG · Agent Runtime · Reliable Systems</h3>
<p align="center">专注构建可观测、可验证、可落地的 AI Agent、企业级知识系统与高可靠后端工程。</p>

<p align="center">
  <a href="https://github.com/shengjidaguai-china/BossHunter/pulls?q=is%3Apr+is%3Amerged+author%3AAlessmorelab"><img src="./assets/badges/boss-prs.svg" alt="查看 Aless 在 BossHunter 已合并的 PR" /></a>
</p>

---

## 📌 Featured Projects

### ⚡ [AnchorKB-Enterprise](https://github.com/Alessmorelab/AnchorKB-Enterprise) — 企业级 Agentic RAG & GraphRAG 知识库观测台
面向真实企业落地的暗黑观测台 AI 知识库工作台，完整打通多格式解析、多路召回、自主推理与量化评测闭环：
- **5 工具 ReAct 智能体**：基于 LangGraph 实现任务拆解、跨轮增量证据池与实时 SSE 执行时间轴，支持混合检索、图谱遍历、Wiki 冲突感知、纯 AST 沙箱计算器与 GraphRAG 全局社区摘要。
- **四路融合与原页溯源**：PostgreSQL 16（`pgvector` + `zhparser` 去停用词全文 + 标题 + 实体图谱）加权 RRF + 上下文精排，点击引用直接在右侧高亮定位 PDF 原页金框，支持在线微调切片并实时重算向量。
- **治理与量化验证**：交互式力导向图谱 + 最短路径追踪、Wiki 红/绿 Diff 冲突审批、SQL 行级 RBAC 隔离与 MCP Server；在 82 份真实规模企业/法律文档无剧透盲测中，回答准确率由纯向量 **33.3%** 提升至智能体 **75.0%**（切片召回 **87.5%**，0 报错）。

### 🩺 [ci-doctor](https://github.com/Alessmorelab/ci-doctor) — 零框架手写 CI 失败诊断 Agent 运行时
受 Pi Coding Agent 启发，**不依赖 LangChain / LangGraph / CrewAI**，用纯 Python 严格四层解耦从零构建的 Agent 内核与评测系统：
- **手写核心运行时**：亲手实现多厂商流式 `tool_calls` 分片拼装、异步 `AgentLoop`（WAL 落盘 / 中断取消 / 运行中插话 Steering / 错误自愈）、Append-only 树形 JSONL 会话（`O(1)` 切分支与断点恢复）、安全红线上下文 Compaction 与多 Job 并行 Subagent 扇出。
- **工程对照评测**：内置「Fixed Workflow vs Autonomous Agent」真实模型对照评测与事件流回放视图（`trace-viewer.html`）；在中段埋藏报错的长日志场景中，证据命中率由固定工作流 **25%** 提升至自主 Agent **100%**。

### 💼 [CareerFlow](https://github.com/Alessmorelab/CareerFlow) — 本地隐私优先的智能求职工作台
完全运行在 `127.0.0.1` 的本地求职协作工作台，数据、简历与 API Key 均留在本机，不依赖任何第三方云服务：
- **人机协同流水线**：覆盖多平台岗位采集、零 AI 调用硬性预筛、按简历逐项打分留证、原版/润色版招呼语生成，以及低频控速投递、HR 回复监测、定制简历生成与超时跟进。
- **全状态机可控**：每一步均可在本地 Web 工作台（React + TypeScript + Vite + Tailwind）独立触发与审阅，严格做到「未经人工确认绝不外发」，前后端具备独立自动化测试（`pytest` + `Vitest`）。

### 🛡️ [RefundGuard](https://github.com/Alessmorelab/RefundGuard) — 高可靠 PostgreSQL 事务退款账务系统
直面真实数据库隔离与一致性边界的退款账务实验工程，全程基于真实 PostgreSQL 事务演练核心金融可靠性：
- **资金一致性设计**：采用整数分记账模型，落地审批状态机、幂等扣款、并发防重与崩溃恢复机制，杜绝浮点误差与重复入账。
- **生产级异步栈**：基于 FastAPI + 异步 SQLAlchemy 2.0 + Alembic + Redis + Docker Compose 编排，配套全异步 `pytest-asyncio` 验证事务边界与异常回滚。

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

![LangGraph](./assets/badges/langgraph.svg) ![Model Context Protocol](./assets/badges/mcp.svg) ![GraphRAG](./assets/badges/graphrag.svg) ![pgvector](./assets/badges/pgvector.svg) ![Pydantic](./assets/badges/pydantic.svg)

**Backend & Infrastructure**

![Python](./assets/badges/python.svg) ![FastAPI](./assets/badges/fastapi.svg) ![PostgreSQL](./assets/badges/postgresql.svg) ![SQLAlchemy](./assets/badges/sqlalchemy.svg) ![Redis](./assets/badges/redis.svg) ![Celery](./assets/badges/celery.svg) ![Docker](./assets/badges/docker.svg)

**Frontend**

![React](./assets/badges/react.svg) ![TypeScript](./assets/badges/typescript.svg) ![Vite](./assets/badges/vite.svg) ![Tailwind CSS](./assets/badges/tailwindcss.svg) ![Ant Design](./assets/badges/antd.svg)

---

## 💬 Connect

欢迎对项目提建议或交流 Agent 运行时、企业级 GraphRAG 与高可靠系统实践，可以直接在 [AnchorKB-Enterprise Issues](https://github.com/Alessmorelab/AnchorKB-Enterprise/issues)、[ci-doctor Issues](https://github.com/Alessmorelab/ci-doctor/issues) 或 [CareerFlow Issues](https://github.com/Alessmorelab/CareerFlow/issues) 留言。
