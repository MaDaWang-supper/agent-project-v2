# Multi-Agent System v2.0 部署指南

## 快速启动（Docker Compose）

### 1. 配置环境变量

```bash
cp .env.example .env
# 编辑 .env，填入你的 API Key 和密钥
```

### 2. 一键启动

```bash
docker-compose up -d
```

服务列表：

| 服务 | 端口 | 说明 |
|------|------|------|
| agent-app | 8000 | FastAPI 主服务 |
| postgres | 5432 | PostgreSQL + pgvector |
| redis | 6379 | 缓存 / 消息队列 |
| langfuse | 3000 | 可观测性平台（可选） |

### 3. 验证部署

```bash
curl http://localhost:8000/health
```

### 4. 查看日志

```bash
docker-compose logs -f agent-app
```

## 手动部署（无 Docker）

### 前提条件

- Python 3.11+
- PostgreSQL 15 + pgvector 扩展
- Redis 7

### 安装步骤

```bash
# 1. 安装依赖
pip install -r requirements.txt

# 2. 配置环境变量
cp .env.example .env
# 编辑 .env

# 3. 初始化数据库
python scripts/init_db.py

# 4. 启动服务
uvicorn server.main:app --host 0.0.0.0 --port 8000
```

## 生产环境建议

1. **修改默认密钥**：`AGENT_JWT_SECRET`、`NEXTAUTH_SECRET`、`SALT`、`ENCRYPTION_KEY`
2. **关闭调试模式**：设置 `AGENT_ENV=production`
3. **配置 HTTPS**：使用 Nginx 或 Traefik 反向代理
4. **数据库备份**：定期备份 `postgres_data` volume
5. **监控告警**：配置 Prometheus + Grafana 监控容器状态
