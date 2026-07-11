# PerLog 后端 — 会话交接（2026-07-11）

> 给在 PerLog 目录新开的会话：这份文档让你 30 秒内进入状态。

## 你在哪儿

这是 **PerLog** 仓库——surong-personal 个人站项目的**后端**（NestJS + MongoDB + JWT）。
前端在隔壁仓库 `../surong-personal`（Next.js）。两者最终部署到同一台阿里云 ECS（docker-compose）。

## 一切的源头：SPEC

**所有需求、API 契约、Mongo schema、验收标准、测试用例都在 `docs/spec/SPEC.md`。**
实现任何东西之前，先读对应章节：
- §2 横切（响应信封 `{success,data}`、错误码表、JWT 流程、env 变量、部署拓扑）
- §3 脚手架 · §4 Auth · §5 Content · §6 Posts · §7 Works · §8 Upload · §9 GitHub 同步 · §10 前端
- §11 跨域契约 · §12 迁移 · §13 用户已确认的决策（不要重新讨论）

进度详情见 `docs/PROGRESS.md`。

## 当前进度（一句话）

- ✅ 阶段 1 SPEC 共识完成
- ✅ 阶段 2a 脚手架完成（10 条 review 发现全修）
- ✅ 阶段 2b Auth 完成（**23/23 e2e 测试全绿**）
- ⏳ **下一步：阶段 2c 业务模块**（Content → Posts → Works → Upload → GitHub 同步）

## 怎么验证现状没坏

```bash
docker compose -f docker-compose.dev.yml up -d   # Mongo 副本集
npm install
npm run build      # 零错误
npm run test:e2e   # 23/23 全绿
```

如果测试起不来：先确认 docker Mongo 在跑（`docker ps` 看到 mongo + rs0 健康）。

## 开发方法论：Loop Engineering

用户要求的多 agent 闭环——**不是单人顺序写**：
1. **PM agent** 提需求 → **Architect agent** 定 API 契约/schema/验收标准/测试用例 → 循环到共识（SPEC 阶段，已完成）
2. **Engineer agent** 按 SPEC 实现 + 写测试 → **Verifier agent** 跑测试 + 对照 §X.4 验收标准对抗性检查 → 不通过修复，最多 3 轮（实现阶段，用 Workflow 工具）

Auth 模块就是用这个闭环做的（1 轮收敛，Verifier 还顺手补了 AC-8 并发/AC-4c 用户名锁定等无专门测试的验收）。阶段 2c 每个域照此办理。

## 已有的可复用基建（别重造）

- **响应信封**：控制器直接 `return data`，`ResponseInterceptor`（全局）包成 `{success:true,data}`
- **错误**：`throw new HttpException({code, message, details}, status)`，`GlobalExceptionFilter`（全局）包成 `{success:false,error:{code,...},requestId}`。错误码见 `src/common/error-code.ts`（可加域码）
- **配置**：用 `AppConfigService` 的 getter，**别直接读 `process.env`**
- **鉴权**：`@Public()` 跳过；默认所有路由要 `JwtAuthGuard`；`@CurrentUser()` 取 `req.user.id`
- **限流**：全局 Mongo 节流器已挂；个别端点要更严用 `@Throttle()`
- **seed**：`SeedService` 已在启动时建一个 admin（env `ADMIN_BOOTSTRAP_USERNAME/PASSWORD`）

## 阶段 2c 每个域的实现套路（照搬 Auth）

1. 读 SPEC §X（对应域）
2. schema → dto → service → controller → module → 注册进 app.module
3. 写 `test/<domain>.e2e-spec.ts` 覆盖 §X.4 的验收标准
4. `npm run build && npm run test:e2e` 全绿
5. （可选）用 Workflow 跑 Engineer↔Verifier 闭环，让 Verifier 对抗性查一遍

## 不要踩的坑（已修过的）

- `/health` 路由冲突：raw `/health` 必须**直接挂 Express**，别用 `setGlobalPrefix({exclude:['health']})`（会和 `@Controller('health')` 撞）
- `@nestjs/throttler` v6：`ThrottlerStorage` 是 **symbol token 不是类**，store 用 `implements` 不用 `extends`；默认 key 是 sha256 哈希，要自定义 `generateKey` 才能存真实 tracker
- refresh 的 Origin 校验必须用 **`allowedOrigins`**（ALLOWED_ORIGINS，CSRF 敏感），不是 `frontendOrigins`（CORS 宽松列表）
- JwtAuthGuard 拒 token 时要**记 AUTH_INVALID_TOKEN 审计日志**
- 测试 env 里 `ALLOWED_ORIGINS` 和 `FRONTEND_ORIGIN` 要**故意不同值**，否则 AC-13 回归测不出来

## 提交规范

- 分支：`main`（小项目，直接 push main）
- commit message 末尾加 `Co-Authored-By: Claude <noreply@anthropic.com>`
- remote：`origin` = https://github.com/SimonSU5/PerLog.git

## 跨仓库提醒

- 前端重构（阶段 2d）发生在 **surong-personal** 仓库，不是这里
- 数据迁移源是 `../surong-personal/data/*.json`（已 git ignore 本地改动，但 GitHub 上保留默认值）
- 明文 GitHub PAT 要轮换（在 surong-personal 的 `.env.local`）
