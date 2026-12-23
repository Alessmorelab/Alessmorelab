<h1 align="center">Hi 👋, I’m XuLiangyan</h1>
<h3 align="center">AI Agents · Enterprise GraphRAG · Agent Runtime · Reliable Systems</h3>
<p align="center">专注构建可观测、可验证、可落地的 AI Agent、企业级知识系统与高可靠后端工程。</p>

<p align="center">
  <a href="https://github.com/shengjidaguai-china/BossHunter/pulls?q=is%3Apr+is%3Amerged+author%3AAlessmorelab"><img src="./assets/badges/boss-prs.svg" alt="查看 Aless 在 BossHunter 已合并的 PR" /></a>
</p>

---

## 📌 Featured Projects

### ⚡ [AnchorKB-Enterprise](https://github.com/Alessmorelab/AnchorKB-Enterprise) — 企业级 Agentic RAG & GraphRAG 知识库
面向中小企业的 AI 知识库，覆盖多格式解析、多路召回、自主推理、引用核验与量化评测：
- **5 工具 ReAct 智能体**：基于 LangGraph 实现任务拆解、跨轮增量证据池与实时 SSE 执行时间轴，支持混合检索、图谱遍历、Wiki 冲突感知、AST 沙箱计算器与全局社区摘要。
- **四路融合与原页溯源**：PostgreSQL 16（`pgvector` + `zhparser` 中文全文 + 标题 + 实体图谱）加权 RRF + 重排，点击引用即可在 PDF 原页高亮定位，支持在线微调切片并实时重算向量。
- **先核验再发布**：逐句比对原文；计算得出的数字独立列式重算，再由程序比对；资料未覆盖的分支机构或制度版本，不套用其他规定。
- **上线所需的能力**：行级 RBAC、API 密钥、操作审计、用量与费用统计、数据保留、备份恢复、容器化部署与 CI，并提供 MCP Server。
- **量化评测**：在 82 份企业（仿真）与法律文档的全库检索中，12 道可答难题的准确率由纯向量 **33.3%** 提升至智能体 **75.0%**，3 道陷阱题全部拒答（2026-12-23 单次实测，[完整结果与已知问题](https://github.com/Alessmorelab/AnchorKB-Enterprise#-四档评测结果)）。

### 🩺 [ci-doctor](https://github.com/Alessmorelab/ci-doctor) — 零框架手写 CI 失败诊断 Agent 运行时
受 Pi Coding Agent 启发，**不依赖 LangChain / LangGraph / CrewAI**，用纯 Python 四层解耦从零构建的 Agent 内核与评测系统：
- **手写核心运行时**：亲手实现多厂商流式 `tool_calls` 分片拼装、异步 `AgentLoop`（WAL 落盘 / 中断取消 / 运行中插话 Steering / 错误自愈）、Append-only 树形 JSONL 会话（`O(1)` 切分支与断点恢复）、安全红线上下文 Compaction 与多 Job 并行 Subagent 扇出。
- **公开基准评测**：接入 [LogDx-CI](https://github.com/eyuansu62/LogDx) 的 35 个真实 GitHub Actions 失败日志，自主 Agent 得分 **0.740**，固定工作流 **0.642**；优势集中在报错不在日志末尾的 12 个样本（**0.670** 对 **0.375**），代价是约 2.9 倍的平均 Token（[逐样本成绩](https://github.com/Alessmorelab/ci-doctor/blob/main/evals/logdx_report.md)）。

### 💼 [CareerFlow](https://github.com/Alessmorelab/CareerFlow) — 本地优先的 AI 求职工作台
运行在 `127.0.0.1` 的求职工作台，没有自建服务器，也不需要注册账号；岗位、沟通记录、简历文件与 API Key 存在本机，评分和写作时只把所需内容发给你选择的 AI 服务：
- **人机协同流水线**：从 BOSS 直聘、智联招聘、前程无忧、猎聘、实习僧采集岗位，先按硬性条件过滤，再按简历逐项打分并写明依据，起草招呼语与定制简历。
- **确认后才发送**：BOSS 直聘与实习僧支持确认后低频投递和进度跟踪，其余平台只读。默认设置下，没有你的确认不会发出任何内容。
- **工程质量**：React + TypeScript + Vite + Tailwind 工作台，支持浅色与深色；前后端均有自动化测试（`pytest` + `Vitest`）与 CI。

### 🛡️ [RefundGuard](https://github.com/Alessmorelab/RefundGuard) — PostgreSQL 事务退款账务与售后助手
围绕数据库隔离与一致性边界的退款账务实验工程，使用模拟账务，在真实 PostgreSQL 事务上验证可靠性：
- **资金一致性设计**：整数分记账、审批状态机、幂等扣款、并发防重与崩溃恢复，避免浮点误差与重复入账。
- **售后助手**：基于 LangGraph 的多轮对话，可查询订单与物流、引用政策条款、生成可修改的退款草稿；每笔申请都需人工审批，模型没有审批或记账权限。
- **异步技术栈**：FastAPI + 异步 SQLAlchemy 2.0 + Alembic + Redis + Docker Compose，支持本地模型、云端模型和无模型的规则模式，测试覆盖并发与故障恢复。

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
