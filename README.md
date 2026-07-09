# Multi-Agent System v2.0

[![Python](https://img.shields.io/badge/Python-3.11-blue)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110-green)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18-61dafb)](https://react.dev)
[![Docker](https://img.shields.io/badge/Docker-Compose-blue)](https://docker.com)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

企业级多智能体对话平台，支持 RAG 知识库、SSE 流式输出、多 LLM 提供商切换、熔断降级和完整的前后端分离架构。

## 核心特性

- **多智能体调度** — Supervisor 意图分类 + 专用 Agent 调度（天气、日程、知识库、工具）
- **多 LLM 支持** — 小米 MiMo / 阿里云通义千问 / 火山引擎豆包，一键切换
- **RAG 知识库** — PDF/TXT 文档上传、向量 Embedding、相似度检索、对话自动引用
- **SSE 流式输出** — 打字机效果实时渲染，支持 Markdown 和代码高亮
- **企业级前端** — React 18 + Ant Design 仪表盘，深色主题，响应式布局
- **安全防护** — Prompt 注入检测、敏感数据脱敏、JWT 认证、限流熔断
- **可观测性** — LangFuse 链路追踪、调用耗时监控
- **容器化部署** — Docker Compose 一键启动，支持生产环境

## 技术架构

```
Frontend (React + Vite + Ant Design)
    |
    | HTTP / SSE
    v
Nginx (80端口) -- 反代 /api --> FastAPI (8000端口)
    |
    +-- Supervisor (意图分类 + Agent 调度)
    |       +-- CalendarAgent
    |       +-- KnowledgeAgent (RAG)
    |       +-- ToolAgent (天气/待办)
    |       +-- PlanningAgent
    |       +-- FallbackChat (LLM 流式)
    |
    +-- PostgreSQL 15 + pgvector (记忆 + 向量检索)
    +-- Redis 7 (缓存 + 用户画像)
    +-- LangFuse (可观测性面板)
```

## 快速开始

### 环境要求

- Docker & Docker Compose
- 或 Python 3.11 + Node.js 20

### Docker 一键部署（推荐）

```bash
# 1. 克隆项目
git clone https://github.com/your-username/agent-project-v2.git
cd agent-project-v2

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env，填入你的 LLM API Key

# 3. 启动所有服务
docker-compose up -d

# 4. 验证
open http://localhost        # 前端界面
open http://localhost:8000/health  # 后端健康检查
```

### 手动开发环境

**后端：**
```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# 启动 PostgreSQL + Redis（需自行安装）
python scripts/init_db.py
uvicorn server.main:app --reload --port 8000
```

**前端：**
```bash
cd frontend
npm install
npm run dev
```

## API 端点

| 方法 | 路径 | 说明 |
|------|------|------|
| `POST` | `/api/v1/auth/register` | 用户注册 |
| `POST` | `/api/v1/auth/login` | 用户登录 |
| `POST` | `/api/v1/chat` | 普通对话 |
| `POST` | `/api/v1/chat/stream` | SSE 流式对话 |
| `GET` | `/api/v1/chat/history/{session_id}` | 会话历史 |
| `POST` | `/api/v1/knowledge/upload` | 上传文档 |
| `GET` | `/api/v1/knowledge/documents` | 文档列表 |
| `POST` | `/api/v1/knowledge/search` | 向量搜索 |
| `GET` | `/health` | 健康检查 |

## 项目结构

```
agent-project-v2/
├── agent/              # 多智能体核心
│   ├── agents/         # 各类 Agent
│   └── scheduler/      # 调度器 + 意图分类
├── common/             # 公共工具（熔断、重试、日志）
├── config/             # 配置管理
├── db/                 # 数据库连接 + 迁移
├── frontend/           # React 前端
├── llm/                # LLM 提供商（MiMo/千问/豆包）
├── memory/             # 记忆系统 + RAG 检索
├── observability/      # LangFuse 可观测
├── security/           # 注入检测 + 脱敏
├── server/             # FastAPI 服务端
│   ├── middlewares/    # 限流中间件
│   └── routes/         # API 路由
├── services/           # 业务逻辑（文档解析、Embedding）
├── tools/              # 工具技能（天气、待办）
├── tests/              # 测试套件
├── scripts/            # 部署脚本
├── docker-compose.yml  # Docker 编排
└── Dockerfile          # 后端镜像
```

## 环境变量

| 变量 | 说明 | 默认值 |
|------|------|--------|
| `AGENT_LLM_PROVIDER` | LLM 提供商 | `mimo` |
| `AGENT_MIMO_API_KEY` | MiMo API Key | - |
| `AGENT_DASHSCOPE_API_KEY` | 阿里云 Key | - |
| `AGENT_ARK_API_KEY` | 火山引擎 Key | - |
| `AGENT_POSTGRES_URL` | 数据库连接 | - |
| `AGENT_REDIS_URL` | Redis 连接 | - |
| `AGENT_JWT_SECRET` | JWT 密钥 | `change-me` |

完整变量见 `.env.example`

## 测试

```bash
pytest tests/ -v
```

## 生产部署

详见 [DEPLOY.md](DEPLOY.md)

## 许可证

MIT License
