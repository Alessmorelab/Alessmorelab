<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img src="./assets/hero-light.svg" width="100%" alt="XuLiangyan：让 AI 的每个结论都有据可查。企业知识库难题准确率 33% 到 75%；35 个真实 CI 故障诊断得分 0.74 对 0.64；开源项目 BossHunter 已合并 2 个 PR。">
</picture>

我做 AI Agent 和它背后的后端系统。四个主要项目解决的是同一类问题：**AI 说得对不对，要查得到依据；钱和消息这类操作，要有人把关。**

| 项目 | 一句话 | 最值得看的 |
| :--- | :--- | :--- |
| ⚡ [**AnchorKB**](#-anchorkb-enterprise) | 企业知识库，答案能点回 PDF 原文 | 数字独立重算，核验通过才发布 |
| 🩺 [**ci-doctor**](#-ci-doctor) | 自动诊断 CI 失败原因 | 不用任何 Agent 框架，运行时全手写 |
| 💼 [**CareerFlow**](#-careerflow) | 跑在自己电脑上的求职助手 | 覆盖 5 个平台，默认确认后才发送 |
| 🛡️ [**RefundGuard**](#%EF%B8%8F-refundguard) | 退款账务与售后助手 | 不重复退款，崩溃后能接着处理 |

---

## 📌 Featured Projects

### ⚡ AnchorKB-Enterprise

**给中小企业用的 AI 知识库：不只给答案，还告诉你答案在原文哪一页。** · [查看项目](https://github.com/Alessmorelab/AnchorKB-Enterprise)

- **难题答得更准**：在 82 份企业（仿真）与法律文档中检索，12 道可答难题的准确率从纯向量的 **33.3%** 提升到智能体的 **75.0%**，3 道陷阱题全部拒答。
- **先核验，再发布**：逐句比对原文；计算得出的数字会独立列式重算，由程序比对；没有依据就拒答。
- **多步推理**：LangGraph 智能体调度 5 种工具，融合向量、中文全文、标题和知识图谱四路检索。
- **按上线要求来做**：行级权限、API 密钥、操作审计、费用统计、备份恢复、容器化部署和 CI。

<sub>LangGraph · FastAPI · PostgreSQL（pgvector + zhparser）· Redis · Celery · React · MCP ｜ 2026-12-23 单次实测，[完整结果与已知问题](https://github.com/Alessmorelab/AnchorKB-Enterprise#-四档评测结果)</sub>

### 🩺 ci-doctor

**从零手写的 Agent 运行时：在冗长的日志里找出 CI 为什么挂了，并给出对应的行号。** · [查看项目](https://github.com/Alessmorelab/ci-doctor)

- **没用 LangChain、LangGraph 或 CrewAI**：流式工具调用拼装、异步循环、中断与插话、会话分支、断点恢复、上下文压缩，全部用纯 Python 实现。
- **用公开基准检验**：在 [LogDx-CI](https://github.com/eyuansu62/LogDx) 的 35 个真实 GitHub Actions 失败日志上，自主 Agent 得 **0.740**，固定流程得 **0.642**。
- **难的样本差距更大**：报错不在日志末尾的 12 个样本，**0.670** 对 **0.375**。代价是平均约 2.9 倍的 Token。

<sub>Python · Pydantic · asyncio · 多 Job 并行子 Agent ｜ 2026-12-23 单次实测，[逐样本成绩](https://github.com/Alessmorelab/ci-doctor/blob/main/evals/logdx_report.md)</sub>

### 💼 CareerFlow

**跑在自己电脑上的求职助手：找岗位、打分、写招呼语、跟进回复，最后由你点头。** · [查看项目](https://github.com/Alessmorelab/CareerFlow)

<a href="https://github.com/Alessmorelab/CareerFlow"><img src="https://raw.githubusercontent.com/Alessmorelab/CareerFlow/main/docs/images/workbench.png" width="100%" alt="CareerFlow 工作台界面，演示数据"></a>

- **一条流水线覆盖 5 个平台**：BOSS 直聘、智联招聘、前程无忧、猎聘、实习僧。先按硬性条件过滤，再逐项打分并写明依据。
- **默认不会替你乱发**：BOSS 直聘和实习僧在你确认后低频投递，其余平台只读。
- **数据留在本机**：没有自建服务器，不用注册；评分和写作时只把所需内容发给你选的 AI 服务。

<sub>Python · React · TypeScript · Vite · Tailwind CSS · pytest + Vitest</sub>

### 🛡️ RefundGuard

**钱不能算错，也不能退两次：在真实 PostgreSQL 事务上验证的退款账务系统。** · [查看项目](https://github.com/Alessmorelab/RefundGuard)

- **账务一致性**：整数分记账、审批状态机、幂等扣款、并发防重，进程崩溃后可以接着处理。
- **AI 只起草，人来批准**：售后助手能查订单、引用政策、起草退款申请，但没有审批和记账权限。
- **没有模型也能跑**：支持云端模型、本地模型和纯规则三种模式。

<sub>LangGraph · FastAPI · SQLAlchemy 2.0 · PostgreSQL · Redis · Docker Compose ｜ 实验项目，使用模拟账务</sub>

---

## 🌍 Open Source Contributions

### 🎯 [BossHunter](https://github.com/shengjidaguai-china/BossHunter) · 2,000+ Star 的智能求职 Agent

[2 个修复已合并](https://github.com/shengjidaguai-china/BossHunter/pulls?q=is%3Apr+is%3Amerged+author%3AAlessmorelab)：

| 已合并的修复 | 用户能看到的变化 |
| :--- | :--- |
| [搜索与导出 · #322](https://github.com/shengjidaguai-china/BossHunter/pull/322) | 搜 `data_engineer` 时只匹配真正的下划线，按筛选条件导出的 CSV 和 Excel 也遵循同一规则。 |
| [七日趋势 · #327](https://github.com/shengjidaguai-china/BossHunter/pull/327) | 七日趋势只展示包含当天的七天。即使横跨元旦，12 月 31 日也排在 1 月 1 日前面。 |

## 🛠️ Tech Stack

**AI & Agents**

![LangGraph](./assets/badges/langgraph.svg) ![Model Context Protocol](./assets/badges/mcp.svg) ![GraphRAG](./assets/badges/graphrag.svg) ![pgvector](./assets/badges/pgvector.svg) ![Pydantic](./assets/badges/pydantic.svg)

**Backend & Infrastructure**

![Python](./assets/badges/python.svg) ![FastAPI](./assets/badges/fastapi.svg) ![PostgreSQL](./assets/badges/postgresql.svg) ![SQLAlchemy](./assets/badges/sqlalchemy.svg) ![Redis](./assets/badges/redis.svg) ![Celery](./assets/badges/celery.svg) ![Docker](./assets/badges/docker.svg)

**Frontend**

![React](./assets/badges/react.svg) ![TypeScript](./assets/badges/typescript.svg) ![Vite](./assets/badges/vite.svg) ![Tailwind CSS](./assets/badges/tailwindcss.svg) ![Ant Design](./assets/badges/antd.svg)

---

## 💬 Connect

想聊 Agent 运行时、企业知识库或高可靠后端，欢迎到 [AnchorKB-Enterprise Issues](https://github.com/Alessmorelab/AnchorKB-Enterprise/issues)、[ci-doctor Issues](https://github.com/Alessmorelab/ci-doctor/issues) 或 [CareerFlow Issues](https://github.com/Alessmorelab/CareerFlow/issues) 留言。
