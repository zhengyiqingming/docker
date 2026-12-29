# LLMOps 腾讯云 Docker 部署说明

本目录是前后端一体化的生产部署包：`Nginx 网关 + Vue 前端 + Flask API + Celery + PostgreSQL + Redis + Weaviate`。

> 升级说明：后端已切换为 **uv + Python 3.12 + LangChain v1**，前端使用 Vite 构建、Nginx 托管静态资源；镜像构建已按新依赖重写。

---

## 1. 目录与架构

```
llmops/
├── docker/                 # 本部署包（含 compose、nginx、初始化 SQL）
│   ├── docker-compose.yaml
│   ├── .env.example
│   ├── nginx/
│   │   ├── nginx.conf
│   │   ├── proxy.conf      # 已关闭代理缓冲，支持 SSE 流式输出
│   │   ├── conf.d/default.conf
│   │   └── ssl/            # HTTPS 证书目录
│   └── postgres/init.sql   # 初始化 uuid-ossp 扩展
├── llmops-api/             # Flask API（Dockerfile 使用 uv.lock）
└── llmops-ui/              # Vue 前端（Dockerfile 使用 yarn.lock）
```

请求链路：

```
浏览器 → llmops-nginx(80/443)
        ├── /api/  → llmops-api:5001
        └── /     → llmops-ui:3000
```

数据库、Redis、Weaviate 仅在 Docker 内部网络暴露，不直接对外开放。

---

## 2. 腾讯云服务器前置条件

- 推荐配置：**4 核 8G 内存 / 50G+ 系统盘**（torch / sentence-transformers 镜像较大）。
- 已安装 Docker 24+ 与 Docker Compose v2：
  ```bash
  docker version
  docker compose version
  ```
- 安全组放行 **80 / 443**（如改端口，放行对应端口）。数据库/Redis 端口无需放行。
- 可选：域名已完成 ICP 备案并解析到服务器公网 IP；HTTPS 可使用腾讯云免费 SSL 证书。

---

## 3. 首次部署

### 3.1 上传代码

将 `llmops-api`、`llmops-ui`、`docker` 三个目录放在同一个父目录下（compose 通过 `../llmops-api`、`../llmops-ui` 构建）。

```bash
cd /opt/llmops        # 示例目录
ls                    # docker  llmops-api  llmops-ui
```

### 3.2 配置环境变量

```bash
cd docker
cp .env.example .env
vim .env
```

必须修改的项：

| 变量 | 说明 |
| --- | --- |
| `SERVICE_IP` | 腾讯云公网 IP |
| `SERVICE_API_PREFIX` | `http://公网IP/api` 或 `https://域名/api` |
| `JWT_SECRET_KEY` | 至少 32 位随机字符串 |
| `POSTGRES_PASSWORD` | 数据库强密码，并与 `SQLALCHEMY_DATABASE_URI` 中的密码保持一致 |
| `REDIS_PASSWORD` | Redis 强密码 |
| `WEAVIATE_API_KEY` | 随机 API Key，需与后端 `WEAVIATE_API_KEY` 一致 |
| `OPENAI_API_KEY` / `OPENAI_API_BASE` | DeepSeek/OpenAI 兼容模型 |
| `QIANFAN_API_KEY` / `QIANFAN_BASE_URL` | 千帆模型（如使用） |
| `DASHSCOPE_API_KEY` | 阿里云百炼（Embedding `text-embedding-v3`，账号需可用/不欠费） |
| `COS_SECRET_ID` / `COS_SECRET_KEY` / `COS_BUCKET` | 腾讯云 COS |
| `GAODE_API_KEY` / `SERPER_API_KEY` | 工具密钥（可选） |
| `ASSISTANT_AGENT_ID` | 辅助 Agent 的应用 ID（首次启动后获取，见 3.7） |

> **安全警告**：原 `docker-compose.yaml` 中曾硬编码 COS、千帆、DashScope、GitHub、JWT、Weaviate、LangSmith、Serper、高德等真实密钥，已随代码泄露，请全部到对应控制台**轮换/重置**。`.env` 与 `nginx/ssl/*` 已加入 `.gitignore`，不要提交。

### 3.3 选择 HTTP 或 HTTPS

**方式 A：IP + HTTP（最快）**

保持 `nginx/conf.d/default.conf` 不变，`.env` 中：

```env
SERVICE_API_PREFIX=http://YOUR_PUBLIC_IP/api
```

**方式 B：域名 + HTTPS**

1. 下载腾讯云 Nginx 格式证书，放到 `docker/nginx/ssl/`；
2. 复制示例并修改域名/证书名：
   ```bash
   cp nginx/conf.d/default.conf nginx/conf.d/default.https.conf
   mv nginx/conf.d/default.http.conf.example nginx/conf.d/default.http.disabled   # nginx 只加载 *.conf
   vim nginx/conf.d/default.https.conf
   ```
3. `.env` 中：
   ```env
   SERVICE_API_PREFIX=https://your-domain.com/api
   GITHUB_REDIRECT_URI=https://your-domain.com/auth/authorize/github
   ```

### 3.4 构建并启动

```bash
cd docker
docker compose build          # 首次构建时间较长（Python 依赖含 torch）
docker compose up -d
docker compose ps             # 等待 llmops-api 状态为 healthy
```

### 3.5 数据库迁移

`llmops-api` 启动时 `MIGRATION_ENABLED=true`，entrypoint 会自动执行 `flask --app app.http.app db upgrade`；Celery 容器不会重复迁移。
首次启动可通过日志确认：

```bash
docker compose logs -f llmops-api
```

如迁移失败，可手动执行：

```bash
docker compose exec llmops-api flask --app app.http.app db upgrade
```

### 3.6 验证

```bash
curl -I http://YOUR_PUBLIC_IP/            # 前端 200
curl http://YOUR_PUBLIC_IP/api/ping       # 后端 ping
```

浏览器访问 `http://YOUR_PUBLIC_IP/`，完成注册/登录、创建应用与知识库。

### 3.7 辅助 Agent ID

首次部署后，在平台创建/初始化“辅助 Agent”应用，将其实例 ID 写入 `.env`：

```env
ASSISTANT_AGENT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

然后重启 API 与 Celery：

```bash
docker compose up -d --force-recreate llmops-api llmops-celery
```

---

## 4. 日常运维

```bash
cd docker
docker compose ps
docker compose logs -f --tail=200 llmops-api
docker compose logs -f --tail=200 llmops-celery
docker compose restart llmops-api
```

### 更新版本

```bash
# 上传/拉取新代码后
cd docker
docker compose build
docker compose up -d
```

### 备份

```bash
# 数据库
docker compose exec -T llmops-db pg_dump -U postgres llmops > backup_$(date +%F).sql

# 持久化目录（默认 /opt/llmops）
tar czf llmops_data_$(date +%F).tar.gz /opt/llmops/storage /opt/llmops/weaviate
```

恢复数据库：

```bash
cat backup_2026-12-29.sql | docker compose exec -T llmops-db psql -U postgres -d llmops
```

---

## 5. 腾讯云注意事项

1. **镜像拉取慢**：为 Docker 配置腾讯云容器镜像加速（TCR），或在本机构建后推送到 TCR，再在服务器 `docker compose pull`。
2. **磁盘空间**：Python 依赖（torch/transformers）镜像可能数 GB，建议系统盘 ≥50G，并定期 `docker system prune`。
3. **内存**：Weaviate + API + Celery + Embedding 模型建议 ≥8G；内存不足会导致容器被 OOM Kill。
4. **HTTPS**：腾讯云 SSL 证书选择 Nginx 格式；证书文件不要提交 Git。
5. **备案**：使用域名访问需完成 ICP 备案；仅 IP 访问可跳过。
6. **防火墙/安全组**：仅放行 80/443（或自定义 `HTTP_PORT/HTTPS_PORT`），不要放行 5432/6379/8080/50051。

---

## 6. 常见问题

| 现象 | 排查 |
| --- | --- |
| 前端能打开，接口 502 | `docker compose ps` 看 api 是否 healthy；`logs llmops-api` 看迁移/依赖报错 |
| Agent 回复不流式/一次性出现 | 确认 `proxy.conf` 的 `proxy_buffering off` 生效；如前面还有腾讯云 CLB，需关闭 CLB 缓冲并加大超时 |
| 上传文件 413 | 调大 `nginx/nginx.conf` 与 `conf.d/default.conf` 的 `client_max_body_size` |
| 图片/文件打不开 | 检查 `SERVICE_API_PREFIX` 是否为公网可访问地址；COS Bucket 权限/域名/跨域配置 |
| 知识库检索 400 `Access denied / overdue payment` | 阿里云百炼账号欠费或未开通 `text-embedding-v3`，充值/开通或更换 Embedding 服务 |
| 数据库连接失败 | 检查 `POSTGRES_PASSWORD` 与 `SQLALCHEMY_DATABASE_URI` 中密码是否一致；若密码含 `@ : / # %` 等字符，需在 URI 中做 URL 编码；db 是否 healthy |
| `uv sync` 构建失败 | 确认 `llmops-api/uv.lock`、`llmops-ui/yarn.lock` 已随代码上传；构建机可访问 PyPI/npm |
| 国内构建访问 PyPI 慢 | 在 `llmops-api/Dockerfile` 构建参数中配置 `UV_INDEX_URL` 镜像源，或使用 TCR 构建 |

---

## 7. 安全清单

- [ ] 已轮换原仓库中泄露的全部密钥
- [ ] `.env`、TLS 私钥未提交 Git
- [ ] 已删除/替换 `nginx/ssl` 下旧域名证书（原证书属于旧域名）
- [ ] 数据库/Redis/Weaviate 端口未对公网开放
- [ ] `JWT_SECRET_KEY`、数据库/Redis 密码为强随机值
- [ ] 已配置 HTTPS（域名场景）
- [ ] 已设置数据库与 storage 定期备份