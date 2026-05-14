# AGENTS.md

## 项目概述

FastAPI + LangChain + LangGraph 的智能运维系统，支持 RAG 知识库问答和 Plan-Execute-Replan AIOps 诊断。

## 环境与安装

- **Python >= 3.11, < 3.14**（`.python-version` 固定 3.13，3.10 不兼容）
- 使用 `uv` 管理依赖：`uv venv && uv pip install -e .`
- **Windows**: 虚拟环境激活用 `.venv\Scripts\activate`；无 `make`，用 `start-windows.bat`/`stop-windows.bat`

## 运行命令

```bash
# ===== Linux/macOS =====
make init        # Docker（Milvus）→ 启动 MCP 服务 + FastAPI → 上传 aiops-docs 到向量库
make start       # 启动 CLS MCP + Monitor MCP + FastAPI（后台）
make stop        # 停止所有服务
make dev         # 开发模式（热重载，前台）
make restart     # stop → start → wait

make format      # ruff format（回退到 black）
make lint        # ruff check
make type-check  # mypy
make test        # pytest（当前无 tests 目录，运行会空过）

# ===== Windows =====
./start-windows.bat   # 在新窗口中启动 Docker + CLS MCP + Monitor MCP + FastAPI + 上传文档
./stop-windows.bat    # 停止所有服务和 Docker
```

## 服务启动顺序（强制）

1. **Docker containers** — `docker compose -f vector-database.yml up -d`（etcd + minio + milvus-standalone + attu）
2. **MCP servers** — `mcp_servers/cls_server.py` (8003) 和 `mcp_servers/monitor_server.py` (8004)
3. **FastAPI** — `uvicorn app.main:app --host 0.0.0.0 --port 9900`

## 服务端口

| 服务 | 端口 | 说明 |
|------|------|------|
| FastAPI | 9900 | 主 API，也托管 static/ 前端 |
| CLS MCP | 8003 | 日志查询（`/mcp` 端点） |
| Monitor MCP | 8004 | 监控数据（`/mcp` 端点） |
| Milvus | 19530 | gRPC | vector-database.yml |
| Attu | 8000 | Milvus Web UI |
| MinIO | 9001 | console（minioadmin/minioadmin） |

## 关键架构

```
app/main.py          → FastAPI 入口，lifespan 中初始化 Milvus 连接
app/config.py        → pydantic_settings.BaseSettings，自动从 .env 加载（case-insensitive）
app/api/             → 路由：chat, aiops, file, health
app/services/        → RAG 服务、向量存储管理、AIOps 诊断服务
app/agent/aiops/     → Plan-Execute-Replan：planner → executor → replanner（循环）
app/agent/mcp_client.py → MCP 全局单例客户端，支持重试拦截器
app/core/llm_factory.py → 通过 ChatOpenAI + DashScope 兼容模式调用通义千问
app/core/milvus_client.py → Milvus 客户端管理器（全局单例 milvus_manager）
mcp_servers/         → 独立的 MCP 服务进程（需与 FastAPI 并行启动）
```

## 重要注意事项

### MCP 服务当前返回模拟数据
`mcp_servers/` 中的 CLS 和 Monitor 服务**返回 mock/模拟数据**。接入真实腾讯云 CLS 需要配置 `TENCENTCLOUD_SECRET_ID`/`TENCENTCLOUD_SECRET_KEY` 并修改 Server 文件中的集成代码。生产环境使用时需注意。

### pymilvus ORM 别名补丁
`milvus_client.py:18-41` 有一个 monkeypatch，强制 `pymilvus.MilvusClient` 使用 `"default"` 别名。这是为了兼容 `langchain_milvus` 内部的 ORM 连接。如果不理解这个补丁，可能会误以为连接问题。

### Milvus Collection 配置
- Collection 名固定为 `"biz"`
- 向量维度固定为 `1024`（text-embedding-v4 对应）
- 维度不匹配时会自动删除并重建 collection（会丢数据）

### 全局模块级单例
以下对象在 import 时即创建（模块级单例），注意 import 副作用：
- `app.config.config` — 配置实例
- `app.core.milvus_client.milvus_manager` — Milvus 客户端
- `app.services.aiops_service.aiops_service` — AIOps 诊断服务

### 日志系统
`app/__init__.py` import 时自动配置 Loguru：控制台 + 按天轮转文件（`logs/app_YYYY-MM-DD.log`，保留 7 天）。

### 代码质量工具链
`pyproject.toml` 中配置了完整的工具链：
- **ruff**（line-length 100，含 isort/I/E/W/F/C/B/UP 规则）
- **black**（line-length 100）
- **mypy**（已配置忽略 dashscope、langchain、pymilvus）
- **bandit**（安全扫描）
- **pre-commit 钩子**（`.pre-commit-config.yaml`：trailing-whitespace、black、isort、ruff、bandit、docformatter、mdformat、commitizen）

### Windows 批处理脚本行为
`start-windows.bat` 会在**新窗口**中启动各服务（使用 `start` 命令），且会**自动检测并修正 `.python-version`** 中的 3.10 到 3.13。停止服务用 `taskkill /FI "WINDOWTITLE eq ..."` 匹配窗口标题。

### tests 目录不存在
当前没有 `tests/` 目录，`make test` / `pytest` 会空过。如果需要写测试，先创建 `tests/` 目录。
