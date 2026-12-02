<div align="center">

<img src="figures/logo2.jpeg" alt="ContextHub logo" width="200">

<h1>ContextHub</h1>

面向多 Agent 协作的上下文管理工具。ContextHub 用统一的 `ctx://` URI 组织记忆、技能、文档和数据湖元数据。
Agent 可以用 `ls`、`read`、`grep` 和 `stat` 浏览这些内容。FastAPI 和 PostgreSQL（pgvector）
负责存储、版本追踪、团队可见性和依赖管理。

[English](README.md) · 中文 · [快速开始](#快速开始-) · [文档](#文档-)
</div>

本仓库 fork 自 [ContextHub](https://github.com/The-AI-Framework-and-Data-Tech-Lab-HK/ContextHub)。

---

## 为什么需要 ContextHub？ 🔎

多个 Agent 协作时，需要查找其他 Agent 的经验、确认自己使用的版本，并及时了解依赖变化。
ContextHub 为每个 Agent 提供私有空间，也支持在团队内共享上下文、管理可见范围和追踪版本。

## ContextHub 管理什么？ 📦

| 上下文类型 | 含义 | 示例 |
|---|---|---|
| **Memory（记忆）** | Agent 在对话中学到的事实、模式和决策 | 一个在月度销售报表中验证有效的 SQL 查询模式 |
| **Skill（技能）** | Agent 发布、版本化并订阅的可复用能力 | "SQL 生成器"技能——订阅者在 breaking change 时收到通知 |
| **Resource（资源）** | Agent 阅读、理解和检索的文档 | Agent 在任务中引用的 API 文档、运维手册或规范文件 |
| **Data-Lake Metadata（数据湖元数据）** | 数据湖表的结构化元数据——表结构、字段、血缘关系 | 表 `orders(user_id, amount, created_at)` 及其上下游依赖关系 |

四者统一在 `ctx://` URI 命名空间下，共享相同的版本控制、可见性和变更传播语义。

> 各上下文类型的研究空白详细分析，请参阅 [Research Positioning](docs/research/research-positioning.md)。

## 核心能力 ✨

| 能力 | 解决什么问题 |
|---|---|
| **文件系统范式** | 所有上下文类型统一为 `ctx://` URI 下的文件——记忆、技能、文档、表元数据共用一套模型 |
| **LLM 原生命令** | Agent 使用 `ls`、`read`、`grep`、`stat` 操作上下文——LLM 天然理解文件操作，无需学习自定义 API |
| **多 Agent 协作** | 团队层级可见性继承（子读父、父不见子）；记忆晋升 `私有 → 团队 → 组织`，`derived_from` 血缘追踪 |
| **版本管理** | 将 Agent 锁定在稳定版本；`is_breaking` 标记防止静默破坏；已发布版本不可变 |
| **变更传播** | 上游变更自动通知所有下游依赖方——无需轮询，不是"最新版覆盖一切" |
| **L0/L1/L2 分层检索** | 向量检索 → BM25 精排 → 按需加载完整内容；相比平坦检索**节省 60–80% token** |
| **租户隔离** | 所有表启用行级安全（RLS）；请求级租户绑定 |
| **PostgreSQL 单库架构** | ACID + RLS + LISTEN/NOTIFY + pgvector 集于一库；无双写、无消息队列 |

## 架构 🏛️

```
         Agents（通过 OpenClaw Plugin / SDK 接入）
              │
              ▼
    ContextHub Server (FastAPI)
    ├── ContextStore       — ctx:// URI 路由
    ├── MemoryService      — 记忆晋升、血缘、团队共享
    ├── SkillService       — 发布、订阅、版本解析
    ├── RetrievalService   — pgvector + BM25 精排
    ├── PropagationEngine  — outbox、重试、依赖分发
    └── ACLService         — 可见性 / 写权限
              │
              ▼
    PostgreSQL + pgvector（单库：元数据 + 内容 + 向量 + 事件）
```

**单数据库。无外部向量库。无消息队列。** 消除双写一致性问题，最小化私有化部署的基础设施复杂度。

---

## 快速开始 🚀

### 启动本地服务

需要 Python 3.12+ 和 Docker Compose。仓库内的 Compose 文件会启动带 pgvector 的 PostgreSQL 16。
使用本机 PostgreSQL 时，参见[本地部署与端到端验证指南](docs/setup/local-setup&end2end-verification-guide-zh.md)。

```bash
git clone https://github.com/dawnbreaker28/ContextHub.git
cd ContextHub

docker compose up -d postgres
docker compose exec postgres pg_isready -h 127.0.0.1 -U contexthub -d contexthub
```

PostgreSQL 显示 `accepting connections` 后，配置 Python 环境、执行迁移并启动 API。

```bash
cp .env.example .env
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e . greenlet -e sdk
alembic upgrade head
uvicorn contexthub.main:app --port 8000
```

另开一个终端运行 `curl http://127.0.0.1:8000/health`，预期返回 `{"status":"ok"}`。
交互式 API 文档位于 <http://127.0.0.1:8000/docs>。

### 试用 Python SDK

在刚才创建的 Python 环境中运行以下示例。示例中的账号和 Agent 由数据库迁移创建。

```python
import asyncio

from contexthub_sdk import ContextHubClient


async def main():
    async with ContextHubClient(
        url="http://127.0.0.1:8000",
        api_key="changeme",
        account_id="acme",
        agent_id="query-agent",
    ) as client:
        memory = await client.memory.add(
            content="Group monthly sales by order date.",
            tags=["sql", "sales"],
        )
        shared = await client.memory.promote(uri=memory.uri, target_team="engineering/backend")
        print(memory.uri)
        print(shared.uri)


asyncio.run(main())
```

脚本先打印私有记忆的 URI，再打印这条记忆在团队空间中的 URI。更多示例见 [SDK 和 API 开发指南](docs/design%20and%20development/development-guide-zh.md)。

---

## 与 OpenClaw 集成 🦞

ContextHub 设计为 [OpenClaw](https://github.com/openclaw/openclaw) 的 **context engine**——替换内置引擎，提供企业级上下文治理。

```bash
# 一条命令安装
pnpm openclaw plugins install -l /path/to/ContextHub/bridge
```

**自动行为（无需修改 Agent 代码）：**

| 事件 | ContextHub 行为 |
|------|----------------|
| Agent 收到用户提问 | `assemble()` — 检索所有可见上下文，将相关内容注入系统提示词 |
| Agent 完成回复 | `afterTurn()` — 提取可复用事实，存为私有记忆 |

**每个会话自动可用的 7 个 Agent 工具：**

`ls` · `read` · `grep` · `stat` · `contexthub_store` · `contexthub_promote` · `contexthub_skill_publish`

### 多 Agent 协作实战

```
组织：engineering/backend ← query-agent        组织：data/analytics ← analysis-agent
                                                     （也可读取 engineering/backend 的上下文）
```

```
1. query-agent 将一个 SQL pattern 存为私有记忆

2. query-agent 将记忆共享给 engineering/backend
   → ctx://team/engineering/backend/memories/shared_knowledge/<memory-id>

3. analysis-agent 提问："月度销售额应该怎么查？"
   → ContextHub 通过 assemble() 自动召回已晋升的 pattern
   → 零人工传递

4. query-agent 发布 breaking Skill v2
   → analysis-agent（pinned 到 v1）继续稳定使用 v1
   → advisory："v2 已发布，包含 breaking changes"
```

> **这和共享文档有什么不同？**
> ContextHub 强制执行可见性边界、追踪 `derived_from` 血缘、
> 沿依赖图传播变更——而不仅仅是"谁最后编辑的就是最新版"。

完整搭建流程请参考 [OpenClaw 集成指南](docs/setup/openclaw-integration-guide.md)。

---

## 路线图 🗺️

- [x] **Phase 1 — MVP 核心** ✅
  Context store（`ctx://` URI 路由）、记忆 / 技能 / 检索 / 传播服务、ACL + RLS + 团队层级、Python SDK、OpenClaw 插件、数据湖载体、Tier 3 集成测试（P-1~P-8、C-1~C-5、A-1~A-4）
- [ ] **Phase 2 — 显式 ACL 与审计** — ACL allow/deny/field mask 叠加层、审计日志、跨团队共享
- [ ] **Phase 3 — 反馈与生命周期** — 质量信号、自动生命周期转换、长文档检索
- [ ] **Phase 4 — 量化评估（ECMB）** — SQL 准确率基准测试、L0/L1/L2 vs 平坦 RAG A/B 实验
- [ ] **Phase 5 — 生产加固** — 多实例（`SKIP LOCKED`）、MCP Server、真实 Catalog 连接器

## 文档 📄

| 文档 | 说明 |
|------|------|
| [OpenClaw 集成指南](docs/setup/openclaw-integration-guide.md) | 将 ContextHub 作为 OpenClaw context engine 的完整 5 终端搭建 |
| [本地部署与端到端验证](docs/setup/local-setup&end2end-verification-guide-zh.md) | 开发环境搭建、数据库迁移、端到端 demo |
| [MVP 验证计划](docs/mvp%20verification/mvp-verification-plan.md) | 三层验证：自动化测试 → API 闭环 → 运行时合同 |
| [开发者指南](docs/design%20and%20development/development-guide-zh.md) | API 概览、SDK 参考、技术选型、项目结构 |

## 参考文献 📚

- [AI Agent Memory Architectures](https://zylos.ai/research/2026-03-09-multi-agent-memory-architectures-shared-isolated-hierarchical) — Zylos Research, 2026
- [Multi-Agent Memory Systems for Production](https://mem0.ai/blog/multi-agent-memory-systems) — Mem0, 2026
- [Governed Memory](https://arxiv.org/abs/2603.17787) — Taheri, 2026
- [Collaborative Memory](https://arxiv.org/abs/2505.18279) — 多用户记忆共享 + 动态 ACL
- [OpenViking](https://github.com/volcengine/OpenViking) — 核心设计理念来源（个人版上下文管理）
- [Model Context Protocol](https://www.anthropic.com/news/model-context-protocol) — Anthropic, 2024

## 许可证 ⚖️

[Apache License 2.0](LICENSE)
