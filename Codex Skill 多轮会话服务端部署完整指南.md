# Codex Skill 多轮会话服务端部署完整指南

> 将已经在本地跑通的 Codex `SKILL.md`（包含脚本、参考资料、资源与校验器）部署为支持多轮会话的 HTTP API。
>
> 本指南不依赖 Cloudflare Sandbox，默认使用 Node.js 20、TypeScript、Codex SDK、PostgreSQL、Redis、BullMQ 和 Docker Compose。

## 1. 目标与适用范围

最终服务形态：

```text
客户端
  |
  | 业务 JWT / API Token
  v
API 服务
  |- 用户鉴权
  |- 参数校验
  |- Session 所有权校验
  |- 幂等检查
  |- PostgreSQL
  `- 投递 BullMQ
          |
          v
Codex Worker
  |- 按 Session 加锁
  |- startThread / resumeThread
  |- 显式调用固定 Skill
  |- 执行 Skill 脚本
  |- 服务端再次运行 Validator
  `- 保存结果
```

基础版本适合以下场景：

- Skill、脚本和 Validator 均由服务方维护并信任。
- 用户只提交文本和受限文件。
- 用户不能提交任意 Shell、Python 或 JavaScript 并要求执行。
- 用户不能动态安装任意依赖。
- 对外只提供固定业务能力，而不是远程 Codex Shell。

如果 Skill 会执行用户代码、安装用户指定的依赖，或者处理不可信代码仓库，普通共享 Docker Worker 不能作为唯一安全边界。此时需要每个 Session 或每个 Run 使用独立容器、Kubernetes Pod、gVisor、Kata Containers 或 microVM。仍然不强制使用 Cloudflare Sandbox。

## 2. 三种必须持久化的状态

多轮会话不是只保存一个 `threadId`：

```text
PostgreSQL
  session、message、run、codexThreadId

CODEX_HOME
  Codex 配置、认证、本地 Thread/Session 状态

workspace
  用户上传文件、中间文件和多轮生成结果
```

只保存 `codexThreadId`，容器重启或换机器后可能无法恢复。只保存 `CODEX_HOME` 而不保存 workspace，多轮文件状态仍然会丢失。

建议显式设置：

```text
CODEX_HOME=/data/codex-home
WORKSPACE_ROOT=/data/workspaces
```

不要只修改 `HOME`。OpenAI 官方文档明确将 `CODEX_HOME` 定义为 Codex 状态根目录。

## 3. 准备现有 Skill

假设 Skill 名为 `my-skill`：

```text
my-skill/
|- SKILL.md
|- scripts/
|- references/
|- assets/
|- agents/
|  `- openai.yaml
`- validators/
```

### 3.1 检查 SKILL.md

```md
---
name: my-skill
description: 说明什么时候使用这个 Skill，以及什么时候不应使用。
---

# 输入

读取当前 Run 目录下的 input.json。

# 工作目录

持续项目目录是 workspace/project。

# 输出

必须生成当前 Run 的 output/result.json。

# 校验

必须执行规定的校验。
校验失败不得声称任务成功。
```

`name` 和 `description` 是必需字段。服务端显式调用时使用 frontmatter 中的 `name`：

```text
$my-skill
```

### 3.2 建议关闭隐式调用

`agents/openai.yaml`：

```yaml
policy:
  allow_implicit_invocation: false
```

服务端每一轮都显式调用固定 Skill，不依赖模型根据描述自行判断。

### 3.3 避免同名 Skill

不要同时在 `/etc/codex/skills` 和当前 workspace 的 `.agents/skills` 中安装两个同名 Skill。官方文档说明同名 Skill 不会合并，可能造成选择歧义。

生产镜像中的共享 Skill 推荐放在：

```text
/etc/codex/skills/my-skill
```

## 4. 部署前先做本地冒烟测试

确认环境：

```bash
node --version
codex --version
git --version
```

Codex TypeScript SDK 需要 Node.js 18 或更高版本，推荐 Node.js 20。

Linux 安装 Bubblewrap：

```bash
sudo apt update
sudo apt install bubblewrap
```

创建测试仓库：

```bash
mkdir codex-skill-smoke
cd codex-skill-smoke
git init
mkdir -p .agents/skills
cp -R /你的路径/my-skill .agents/skills/my-skill
```

在 Codex 中执行：

```text
$my-skill

执行一次最小测试，并完成全部校验。
```

部署前至少确认：

- Skill 能被识别。
- 脚本依赖完整。
- Validator 能返回正确退出码。
- 输出文件位置固定。
- 输入不合法时可以确定性失败。

## 5. 创建服务端项目

```bash
mkdir codex-skill-service
cd codex-skill-service

npm init -y

npm install \
  @openai/codex-sdk \
  express \
  zod \
  pg \
  ioredis \
  bullmq \
  redlock \
  pino

npm install -D \
  typescript \
  tsx \
  @types/node \
  @types/express
```

推荐目录：

```text
codex-skill-service/
|- skill/
|  `- my-skill/
|- src/
|  |- api.ts
|  |- worker.ts
|  |- codex-adapter.ts
|  |- validator.ts
|  |- db.ts
|  |- queue.ts
|  |- workspace.ts
|  `- migrate.ts
|- migrations/
|  `- 001_init.sql
|- config/
|  `- codex.toml
|- Dockerfile
|- docker-compose.yml
|- package.json
|- package-lock.json
|- tsconfig.json
|- .dockerignore
|- .gitignore
`- .env.example
```

提交 `package-lock.json`，生产镜像使用 `npm ci`。不要使用 `latest` 或不受控的浮动依赖版本。

## 6. 设计 Session 工作目录

每个 Session 使用独立目录：

```text
/data/workspaces/{sessionId}/
|- project/
|- uploads/
`- runs/
   `- {runId}/
      |- input.json
      `- output/
         |- result.json
         `- artifacts/
```

规则：

- `sessionId` 和 `runId` 均由服务端生成 UUID。
- 客户端不能提交工作目录路径。
- 上传文件使用服务端生成的文件名。
- 原始文件名只作为数据库元数据。
- 使用 `realpath` 验证最终路径仍位于当前 Session 根目录内。
- 拒绝绝对路径、`../`、符号链接和硬链接。

推荐的 `result.json`：

```json
{
  "schemaVersion": 1,
  "summary": "处理完成",
  "validation": {
    "passed": true,
    "checks": []
  },
  "artifacts": [
    {
      "path": "artifacts/report.pdf",
      "mimeType": "application/pdf"
    }
  ]
}
```

## 7. PostgreSQL 表结构

`migrations/001_init.sql`：

```sql
CREATE TABLE sessions (
  id uuid PRIMARY KEY,
  user_id text NOT NULL,
  codex_thread_id text,
  workspace_rel text NOT NULL UNIQUE,
  skill_name text NOT NULL,
  skill_version text NOT NULL,
  runner_version text,
  status text NOT NULL DEFAULT 'open'
    CHECK (status IN ('open', 'closed')),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE messages (
  id uuid PRIMARY KEY,
  session_id uuid NOT NULL
    REFERENCES sessions(id) ON DELETE CASCADE,
  client_message_id text,
  role text NOT NULL
    CHECK (role IN ('user', 'assistant')),
  content jsonb NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX message_idempotency
  ON messages(session_id, client_message_id)
  WHERE client_message_id IS NOT NULL;

CREATE TABLE runs (
  id uuid PRIMARY KEY,
  session_id uuid NOT NULL
    REFERENCES sessions(id) ON DELETE CASCADE,
  input_message_id uuid NOT NULL UNIQUE
    REFERENCES messages(id),
  status text NOT NULL CHECK (
    status IN (
      'queued',
      'running',
      'validating',
      'succeeded',
      'failed',
      'timed_out',
      'cancel_requested',
      'cancelled',
      'unknown'
    )
  ),
  result jsonb,
  error jsonb,
  started_at timestamptz,
  finished_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX one_active_run_per_session
  ON runs(session_id)
  WHERE status IN (
    'queued',
    'running',
    'validating',
    'cancel_requested'
  );

CREATE INDEX runs_status_created_at
  ON runs(status, created_at);

CREATE INDEX messages_session_created_at
  ON messages(session_id, created_at);
```

`unknown` 状态不可省略。如果 Worker 在 Codex 已经执行、但数据库尚未保存结果时崩溃，不能盲目重试，因为 workspace 或外部系统可能已经发生变化。

## 8. HTTP API 设计

推荐接口：

```text
POST   /v1/sessions
POST   /v1/sessions/:sessionId/messages
GET    /v1/sessions/:sessionId
GET    /v1/sessions/:sessionId/messages
GET    /v1/runs/:runId
POST   /v1/runs/:runId/cancel
DELETE /v1/sessions/:sessionId
```

### 8.1 创建 Session

```http
POST /v1/sessions
Authorization: Bearer <业务 JWT>
```

响应：

```json
{
  "sessionId": "6754e955-cf25-42b7-8168-f27d4cffb526",
  "status": "open"
}
```

### 8.2 发送消息

```http
POST /v1/sessions/{sessionId}/messages
Authorization: Bearer <业务 JWT>
Idempotency-Key: f2cc8fb9-53e5-42e3-92de-b765e8078d1d
Content-Type: application/json
```

```json
{
  "content": "继续修改上一轮文档，把标题改成中文"
}
```

立即返回 HTTP 202：

```json
{
  "messageId": "msg_uuid",
  "runId": "run_uuid",
  "status": "queued"
}
```

客户端查询：

```http
GET /v1/runs/{runId}
```

不要让 HTTP 请求等待 Codex 执行完成。长任务容易被 Nginx、负载均衡器或移动网络提前断开。后续可以增加 SSE 或 WebSocket 推送业务状态，但不要直接把实验性的 Codex App Server WebSocket 暴露到公网。

## 9. 两层认证不能混淆

系统中有两套完全不同的认证：

1. 用户访问你的业务 API 的 JWT/API Token。
2. Codex Runner 访问 OpenAI 的认证。

客户端只能获得你的 `sessionId`，不能获得或提交 `codexThreadId`。

每个 Session 查询都必须同时检查用户：

```sql
SELECT *
FROM sessions
WHERE id = $1
  AND user_id = $2;
```

不能先只按 `sessionId` 查询，再在应用代码里“顺便判断”用户，否则容易产生 IDOR 越权漏洞。

客户端还不能控制：

- Skill 名称或路径。
- Codex 模型。
- workspace。
- sandbox 模式。
- approval policy。
- Shell 命令。
- Validator。
- 网络权限。

## 10. 实现多轮 Codex Adapter

官方稳定确认的 TypeScript SDK 用法：

```ts
const codex = new Codex();
const thread = codex.startThread();
const result = await thread.run("...");
const resumed = codex.resumeThread(threadId);
```

建议把所有 SDK 版本相关代码集中在 `src/codex-adapter.ts`：

```ts
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();

export async function runTurn(args: {
  codexThreadId: string | null;
  skillName: string;
  workspace: string;
  runId: string;
  userMessage: string;
}) {
  const options = {
    workingDirectory: args.workspace,
    sandboxMode: "workspace-write",
  };

  const thread = args.codexThreadId
    ? codex.resumeThread(args.codexThreadId, options)
    : codex.startThread(options);

  const prompt = [
    `$${args.skillName}`,
    "",
    `本轮 ID：${args.runId}`,
    `工作目录：${args.workspace}`,
    `输入文件：${args.workspace}/runs/${args.runId}/input.json`,
    "",
    "执行 Skill 的完整流程。",
    "必须生成结构化输出并完成全部校验。",
    "不得访问当前 Session workspace 以外的路径。",
    "",
    "用户输入：",
    JSON.stringify({ content: args.userMessage }),
  ].join("\n");

  const result = await thread.run(prompt);

  return {
    finalResponse: result.finalResponse,
    thread,
  };
}
```

### 10.1 SDK 版本差异警告

OpenAI 官方当前 SDK 简介没有确认以下 TypeScript 字段的精确名称：

```text
workingDirectory
sandboxMode
resumeThread 的 options 参数
Thread ID 属性名
取消和流式事件参数
```

因此上述 Adapter 是结构示例，不要在没有类型检查的情况下盲目复制。锁定 SDK 版本后执行：

```bash
npm exec tsc --noEmit

rg -n \
  "startThread|resumeThread|workingDirectory|sandboxMode" \
  node_modules/@openai/codex-sdk
```

不要使用 `as any` 绕过类型错误。升级 SDK 时应让编译失败暴露不兼容修改。

## 11. 同一 Session 必须串行

多轮不等于同一 Thread 可以并发：

```text
第一轮完成 -> 第二轮开始 -> 第三轮开始
```

第一版建议：

- 同一个 Session 已有 `queued/running/validating` Run 时，新请求返回 `409 SESSION_BUSY`。
- 不同 Session 可以并发。
- PostgreSQL 唯一索引提供最终约束。
- Redis 锁负责运行时协调。

只使用固定 TTL 的 Redis 锁不够。任务超过 TTL 后，另一个 Worker 可能进入同一个 Session。生产需要：

- 锁自动续租。
- Worker heartbeat。
- fencing token。
- 锁失效后旧 Worker 不能提交结果。

不要在整个 Codex 执行期间保持 PostgreSQL `SELECT FOR UPDATE` 事务，否则会长期占用连接和锁。

## 12. 幂等与队列可靠性

每条客户端消息必须提供 `Idempotency-Key`，数据库约束：

```text
UNIQUE(session_id, client_message_id)
```

相同幂等键的重复请求应返回原来的 `messageId/runId`，不能重新执行。

发送消息的正确顺序：

1. 开启 PostgreSQL 短事务。
2. 校验 Session 所属用户。
3. 检查幂等键。
4. 插入 user message。
5. 插入 queued run。
6. 提交事务。
7. 投递 BullMQ。

数据库提交后、Redis 投递前仍可能崩溃。最低限度增加 Reconciler：

```sql
SELECT id
FROM runs
WHERE status = 'queued'
ORDER BY created_at
LIMIT 100;
```

定时重新投递缺失任务，使用：

```text
BullMQ jobId = runId
```

更严格的生产方案使用 Transactional Outbox。不要假设 PostgreSQL 和 Redis 可以共享同一个事务。

## 13. 服务端必须再次运行 Validator

不能仅相信 Codex 回复中的“验证通过”。Validator 必须由编排层直接执行：

```ts
import { spawn } from "node:child_process";

const child = spawn(
  "node",
  [
    "/etc/codex/skills/my-skill/validators/validate.mjs",
    "--workspace",
    workspace,
    "--run-id",
    runId,
  ],
  {
    shell: false,
    timeout: 60_000,
    env: {
      PATH: "/usr/local/bin:/usr/bin:/bin",
      LANG: "C.UTF-8",
    },
  },
);
```

要求：

- `shell: false`。
- 参数数组调用。
- 可执行文件路径固定。
- 用户不能选择 Validator。
- 不继承数据库密码、Redis 密码或 OpenAI Key。
- 非零退出码代表失败。
- 校验结果必须再次通过 JSON Schema。
- 通过校验后才能发布产物。

禁止：

```ts
exec(`validate --input ${userInput}`);
```

这会引入命令注入。

## 14. Codex 配置

`config/codex.toml`：

```toml
sandbox_mode = "workspace-write"
approval_policy = "never"
```

服务端是 Headless 环境，不能等待人工点击批准。`approval_policy = "never"` 不代表自动放开所有权限，而是任务不能依赖交互审批。

Linux Runner 通常需要：

```text
bubblewrap
git
ca-certificates
Skill 所需 Python/Node/字体/浏览器/系统库
```

不要通过 `privileged: true` 解决 Bubblewrap 问题，应正确配置宿主机用户命名空间、AppArmor 和 Bubblewrap。

## 15. Codex Runner 认证

自动化默认使用 API Key。通过 stdin 登录：

```bash
export CODEX_HOME=/data/codex-home
mkdir -p "$CODEX_HOME"

printenv OPENAI_API_KEY |
  codex login --with-api-key

codex login status
```

注意：

- `CODEX_API_KEY` 官方只支持单次 `codex exec`，不能假设它适用于 SDK。
- 不要写 `new Codex({ apiKey: ... })`，除非锁定版本的类型明确支持。
- `CODEX_HOME/auth.json` 等同密码。
- 不提交到 Git。
- 不写入镜像。
- 不进入普通日志或普通文件备份。
- 正式生产使用 Secret Manager。
- 完成 Runner 认证后，尽量不要让 Skill 子进程继承 `OPENAI_API_KEY`。

## 16. Dockerfile

```dockerfile
FROM node:20-bookworm-slim AS build

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

COPY tsconfig.json ./
COPY src ./src
RUN npm run build

FROM node:20-bookworm-slim

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       bubblewrap ca-certificates git python3 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev
RUN npm install -g @openai/codex

COPY --from=build /app/dist ./dist
COPY migrations ./migrations
COPY config/codex.toml /etc/codex/config.toml
COPY skill/my-skill /etc/codex/skills/my-skill

RUN useradd --uid 10001 --create-home appuser \
    && mkdir -p /data/codex-home /data/workspaces \
    && chown -R appuser:appuser /data

ENV NODE_ENV=production
ENV CODEX_HOME=/data/codex-home
ENV WORKSPACE_ROOT=/data/workspaces

USER appuser

CMD ["node", "dist/api.js"]
```

构建常见坑：

- 不要把 macOS 的 `node_modules` 复制进 Linux 镜像。
- Shell 脚本必须有执行权限。
- Windows 编辑过的 Shell 脚本注意 CRLF。
- Skill 需要的字体、浏览器、LibreOffice、Python 包和系统库必须明确安装。
- 根用户构建，非 root 用户运行。
- 不挂载 Docker Socket。
- 锁定 Codex CLI、SDK、Node 和系统依赖版本。

## 17. Docker Compose 基础内测版

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: codex_skill
      POSTGRES_USER: codex
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redis_data:/data
    restart: unless-stopped

  api:
    build: .
    command: ["node", "dist/api.js"]
    environment:
      DATABASE_URL: postgres://codex:${POSTGRES_PASSWORD}@postgres:5432/codex_skill
      REDIS_URL: redis://redis:6379
      SKILL_NAME: my-skill
      SKILL_VERSION: 1.0.0
    ports:
      - "127.0.0.1:3000:3000"
    depends_on:
      - postgres
      - redis
    restart: unless-stopped

  worker:
    build: .
    command: ["node", "dist/worker.js"]
    environment:
      DATABASE_URL: postgres://codex:${POSTGRES_PASSWORD}@postgres:5432/codex_skill
      REDIS_URL: redis://redis:6379
      CODEX_HOME: /data/codex-home
      WORKSPACE_ROOT: /data/workspaces
      SKILL_NAME: my-skill
      SKILL_VERSION: 1.0.0
      WORKER_CONCURRENCY: 2
    volumes:
      - codex_data:/data
    depends_on:
      - postgres
      - redis
    stop_grace_period: 15m
    restart: unless-stopped

volumes:
  postgres_data:
  redis_data:
  codex_data:
```

注意：

- PostgreSQL 和 Redis 不发布宿主机公网端口。
- API 只绑定 `127.0.0.1`，前面使用 Nginx 或 Caddy 提供 HTTPS。
- `.env` 必须加入 `.gitignore`。
- 正式环境使用 Secret Manager，不依赖明文 `.env`。

基础内测版可以暂时使用共享 Worker 和持久卷，但它不等于安全的公开多租户方案。

## 18. 部署顺序

```bash
docker compose build

docker compose up -d postgres redis

docker compose run --rm migrate

docker compose run --rm worker sh
```

在临时 Worker 中完成 Codex 登录并验证状态，然后启动服务：

```bash
docker compose up -d api worker
docker compose ps
docker compose logs -f api worker
```

生产环境还应配置：

- PostgreSQL 自动备份。
- Redis 持久化或可重建策略。
- HTTPS。
- 主机防火墙。
- 日志轮转。
- CPU、内存、PID、磁盘和文件数量限制。
- OpenAI Project 预算和费用告警。

## 19. 必须执行的验收测试

### 19.1 首轮创建 Thread

1. 创建 Session。
2. 发送第一条消息。
3. 等待 Run 成功。
4. 数据库中确认写入 `codex_thread_id`。
5. workspace 中确认生成结果。

### 19.2 真正的多轮

1. 对相同 Session 发送“继续修改上一轮结果”。
2. 确认没有创建新的 Thread ID。
3. 确认上一轮 workspace 文件仍存在。
4. 确认新结果正确引用上一轮状态。

### 19.3 Worker 重启恢复

```bash
docker compose restart worker
```

重启后对原 Session 发送第三轮，必须继续使用原 Thread。

### 19.4 同 Session 并发

同时发送两条消息，预期：

```text
一条 202
一条 409 SESSION_BUSY
```

数据库不能出现两个 Active Run。

### 19.5 幂等重试

使用相同 `Idempotency-Key` 重复请求，不应生成第二个 Run。

### 19.6 Validator 失败

模型即使回复“处理完成”，只要 Validator 非零退出，Run 就必须失败。

### 19.7 队列恢复

模拟数据库写成功但 `queue.add()` 失败，确认 Reconciler 能重新投递 queued Run。

### 19.8 跨用户访问

用户 A 查询用户 B 的 Session，必须返回 404 或 403。

### 19.9 路径穿越

测试 `../../etc/passwd`、绝对路径、符号链接、恶意 ZIP，全部必须被拒绝。

### 19.10 凭证泄漏

使用测试 Canary 环境变量验证 Skill 子进程和普通日志拿不到服务端秘密。不要使用真实 API Key 做泄漏测试。

## 20. Skill 与 Runner 升级策略

不要让一个长期 Session 在中途突然更换 Skill 大版本。数据库至少记录：

```text
skill_version
runner_version
SDK 精确版本
Codex Runtime 版本
镜像 digest
模型名称和关键配置
```

推荐策略：

1. 新 Session 使用新镜像和新 Skill。
2. 旧 Session 暂时继续使用原版本。
3. Skill 大版本变化时，不直接继续旧 Thread。
4. 必要时创建新 Thread，只迁移经过过滤的结构化摘要和用户文件。
5. 先 Canary，再全量发布。

如果为每个 Session 固定 Skill 副本，可以在创建 Session 时将指定版本复制到：

```text
/data/workspaces/{sessionId}/.agents/skills/my-skill
```

此时不要再让 `/etc/codex/skills` 中存在同名 Skill。

滚动升级时：

- 新 Worker 停止使用浮动镜像标签。
- 老 Worker 收到 SIGTERM 后停止领取新任务。
- 等待当前 Turn 结束再退出。
- `stop_grace_period` 大于最长正常 Turn。
- 数据库先做向后兼容的扩展迁移，再清理旧字段。

## 21. 备份与恢复

完整备份集合：

```text
PostgreSQL
每个 Session 的 CODEX_HOME 状态
每个 Session 的 workspace
对象存储中的产物
Skill/Validator/Runner 版本信息
```

备份时不能只复制数据库。恢复演练必须验证：

1. PostgreSQL 恢复成功。
2. workspace 恢复成功。
3. `CODEX_HOME` 恢复成功。
4. 原 Thread ID 可以 `resumeThread()`。
5. 能继续下一轮并通过 Validator。
6. 原产物仍可访问。

快照前应获取 Session 锁，避免正在追加的 Thread 状态与 workspace 文件不一致。

## 22. 公开多租户前必须升级

不能采用以下结构开放公网：

```text
所有用户
  -> 同一个 Worker
  -> 同一个 CODEX_HOME
  -> 挂载整个 /data/workspaces
  -> Runner 内存在真实 API Key
```

最低可接受结构：

```text
API / Queue
  |
  v
受限 Job Launcher
  |
  v
每个 Session 独立 Runner
  |- 独立 workspace
  |- 独立 CODEX_HOME
  |- Skill 和 Validator 只读
  |- 非 root
  |- 无 Docker Socket
  |- CPU/内存/PID/磁盘限制
  `- 受限出站网络
```

### 22.1 API Key 是严重风险

如果真实 OpenAI API Key 位于 Runner 环境变量中，用户可能通过 Prompt 注入诱导 Codex 或 Skill 脚本读取并返回密钥。更稳妥的生产架构：

```text
Runner 中没有真实 OpenAI Key
  |
  v
内部 OpenAI API Proxy / 凭证 Broker
  |- 保存真实 Key
  |- 校验短期 Job Token
  |- 每 Job 配额
  |- 限制可调用接口
  `- 注入 Authorization
```

如果当前 SDK 版本无法满足凭证代理要求，在完成其他强隔离之前，不建议将服务开放给任意公网用户。

### 22.2 Docker 最低加固

独立 Runner 至少考虑：

```yaml
user: "10001:10001"
read_only: true
cap_drop:
  - ALL
security_opt:
  - no-new-privileges:true
pids_limit: 128
mem_limit: 2g
cpus: "1.5"
```

同时：

- 禁止 `privileged`。
- 禁止 host PID、host IPC 和 host network。
- 禁止挂载 `/var/run/docker.sock`。
- `/tmp` 使用有大小限制的 tmpfs。
- 只挂载当前 Session 的 workspace 和 Codex 状态。
- 出站网络默认拒绝，精确放行必要目标。
- 阻断私网、localhost 和 `169.254.169.254`。
- 高风险用户代码使用 gVisor、Kata Containers 或 microVM。

## 23. 常见问题与排查

| 问题 | 典型后果 | 正确处理 |
|---|---|---|
| 只保存 `threadId` | 重启后无法恢复 | 同时持久化 `CODEX_HOME` |
| 只保存 Codex 状态 | 多轮文件丢失 | 同时持久化 workspace |
| 同一 Thread 并发 | 上下文和文件混乱 | Session 严格串行 |
| HTTP 同步等待 | 反向代理超时 | 返回 202，异步查询 |
| BullMQ 自动重试 Turn | 重复执行副作用 | 模糊状态标记 `unknown` |
| Redis 锁不续租 | 两个 Worker 同时运行 | heartbeat + fencing token |
| 长事务包住 Codex | 数据库连接耗尽 | 状态切换使用短事务 |
| 用户控制路径 | 路径穿越 | 服务端 UUID + realpath |
| `exec()` 拼用户输入 | 命令注入 | `spawn` 参数数组 |
| 只相信模型校验 | 假成功 | 编排层重新运行 Validator |
| `.env` 提交 Git | 密钥泄漏 | Secret Manager |
| Runner 使用 root | 影响范围扩大 | 非 root + cap drop |
| Docker Socket 给 API | 近似宿主机 root | 独立受限 Job Launcher |
| Skill 中途升级 | 长会话规则漂移 | 每 Session 固定版本 |
| 多节点各用本地盘 | 任意 Worker 无法 resume | Session 粘性或可靠状态迁移 |
| 日志记录完整正文 | 隐私泄漏 | 默认只记录元数据 |
| 无限长会话 | 成本持续增长 | 最大轮数、预算、摘要换 Thread |
| Skill 无法启动 | 缺少系统依赖 | 在镜像内安装字体、浏览器、Python 包等 |
| Linux 类型/运行报错 | 复制了 macOS `node_modules` | 在 Linux 构建阶段运行 `npm ci` |
| Headless 任务卡住 | 等待人工批准 | 配置非交互审批策略 |
| 网络调用失败 | Sandbox 默认限制网络 | 精确配置必要网络，不要全量开放 |
| SDK 升级后编译失败 | 字段名称变化 | 集中 Adapter，固定版本，禁止 `as any` |

## 24. 成本、隐私和运维要求

至少设置：

- 用户、组织、IP 三层限流。
- 每用户最大并发 Session 数。
- 每 Session 最大 Turn 数和有效期。
- 单轮输入长度和文件大小限制。
- 单轮超时和总 Job 超时。
- 每用户每日 Token/金额预算。
- 模型与推理配置服务端白名单。
- 磁盘字节数、文件数、PID 和日志大小限制。
- 异常费用、失败率和长任务告警。

生产日志默认只记录：

```text
request_id
user_id_hash
session_id
run_id
skill_version
runner_version
model
状态
耗时
Token 用量
错误代码
```

不要默认记录用户 Prompt、上传文件、命令输出、Thread 内容、Cookie、Bearer Token 或 API Key。

删除 Session 时应同步删除：

- 数据库会话和消息。
- workspace。
- 对应 Codex Thread/Session 状态。
- 对象存储产物。
- 缓存和搜索索引。
- 根据留存策略可删除的日志和备份。

## 25. 上线阻断清单

以下项目全部通过后再开放外部用户：

- [ ] 固定 Skill，客户端不能指定 Skill 或 Shell。
- [ ] Session 查询强制校验 `user_id`。
- [ ] 同一 Session 永远只有一个运行中的 Turn。
- [ ] `CODEX_HOME` 和 workspace 都已持久化。
- [ ] 幂等键和唯一索引已经通过并发测试。
- [ ] Validator 由编排层直接执行。
- [ ] Runner 非 root、无 privileged、无 Docker Socket。
- [ ] 每个公开用户 Session 只能看到自己的文件和 Codex 状态。
- [ ] 超时后所有子进程确实停止。
- [ ] 出站网络存在明确限制。
- [ ] Runner 中不存在用户可读取的真实 OpenAI Key。
- [ ] 日志不记录密钥、正文和敏感文件。
- [ ] 删除流程覆盖数据库、Thread、workspace 和产物。
- [ ] 已从真实备份恢复并成功 `resumeThread()`。
- [ ] SDK、Runtime、Skill、Validator 和镜像版本全部固定。
- [ ] 已配置用户配额、Token 预算和费用告警。
- [ ] 已执行恶意 Prompt、跨租户、路径穿越、ZIP 炸弹和费用滥用测试。

## 26. 推荐实施顺序

### 阶段 A：可信内测 MVP

1. 一个固定 Skill。
2. 单机 Docker Compose。
3. 一个 API Worker 和一个 Codex Worker。
4. PostgreSQL + Redis。
5. 同 Session 返回 `409 SESSION_BUSY`。
6. 持久化 `CODEX_HOME` 与 workspace。
7. 异步 `202 + Run 查询`。
8. 服务端直接执行 Validator。

### 阶段 B：可靠性完善

1. Transactional Outbox 或 Reconciler。
2. 锁续租与 fencing token。
3. 超时、取消和孤儿进程清理。
4. 备份恢复演练。
5. Skill/Runner 版本固定与灰度发布。
6. 预算、配额、监控和告警。

### 阶段 C：公开多租户

1. 每 Session 或每 Run 独立 Runner。
2. 独立 workspace 和 `CODEX_HOME`。
3. API Key Proxy/凭证 Broker。
4. 默认拒绝的网络策略。
5. 非 root、只读根文件系统、资源限制。
6. gVisor、Kata Containers 或 microVM 等更强隔离。
7. 完整隐私、留存和删除流程。

## 27. 官方资料

- [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk)
- [Build Skills](https://learn.chatgpt.com/docs/build-skills)
- [Authentication](https://learn.chatgpt.com/docs/auth)
- [Codex environment variables](https://learn.chatgpt.com/docs/config-file/environment-variables)
- [Advanced configuration](https://learn.chatgpt.com/docs/config-file/config-advanced)
- [Sandbox](https://learn.chatgpt.com/docs/sandboxing)
- [App Server](https://learn.chatgpt.com/docs/app-server)

---

文档整理日期：2026-08-12。

涉及 Codex SDK 具体 TypeScript Options、Thread ID 属性、取消和流式事件的部分，部署时必须以项目锁定版本的类型定义为准，并通过 `tsc --noEmit` 和集成测试验证。
