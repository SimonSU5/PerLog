# PerLog 后端 — 开发进度

> 最后更新：2026-07-11
> 方法论：Loop Engineering（PM↔Architect 共识 + Engineer↔Verifier 闭环）
> 源头需求文档：`docs/spec/SPEC.md`（96KB，12 章 + §13 决策）—— 一切的 single source of truth

---

## 仓库关系（重要）

本仓库 **PerLog**（https://github.com/SimonSU5/PerLog）= 后端（NestJS + MongoDB + JWT）。
前端在另一仓库 **surong-personal**（https://github.com/SimonSU5/personal-site，纯 Next.js）。
本地开发时两者并排：`../surong-personal` 是前端，本目录是后端。
部署时（阶段集成期）单台阿里云 ECS 上 docker-compose 把 mongo+backend+frontend+nginx 编排在一起。

---

## 总体进度

| 阶段 | 状态 | 说明 |
|---|---|---|
| **阶段 1：SPEC 共识** | ✅ 完成 | 8 域 PM↔Architect 闭环，7/8 共识，产出 96KB SPEC（`docs/spec/`） |
| **阶段 1 检查点** | ✅ 通过 | 8 个开放问题用户已拍板（SPEC §13） |
| **阶段 2a：脚手架** | ✅ 完成 | NestJS 骨架；10 条 review 发现全部修复；build 零错误 |
| **阶段 2b：Auth** | ✅ 完成 | users/JWT access+refresh 轮换/家系撤销/3 类限流/guard/seed；23/23 e2e 全绿 |
| 阶段 2c：业务模块 | ⏳ 下一步 | Content / Posts / Works / Upload(OSS) / GitHub 同步（SPEC §5–§9） |
| 阶段 2d：前端重构 | ⏳ 待开始 | 在 surong-personal 仓库：api-client、AuthContext、RSC fetch、删除旧 API 路由 |
| 数据迁移 | ⏳ 待开始 | `../surong-personal/data/*.json` → MongoDB（迁移脚本 `scripts/migrate-json-to-mongo.ts`） |
| 集成与 e2e | ⏳ 待开始 | 生产 docker-compose / nginx / 端到端冒烟 |

---

## 用户确认的关键决策（SPEC §13）

- OSS：**Bucket 公共读**；ICP 备案用户负责
- 现有明文 GitHub PAT：**部署后重新输入**（不迁移明文，仓库里的需轮换）
- 用户角色：**仅 admin**（seed 一个，role='admin'）
- 后端实例：**单实例 v1**（sync 用 in-process mutex）
- featured 上限：8
- Mongo：**单节点副本集**（开事务，delete+tombstone 原子）
- 前端构建 fallback：不设

---

## 已完成的代码（阶段 2a + 2b）

### 脚手架（`src/`，SPEC §2/§3）
- `main.ts` — 引导顺序（helmet frameguard=DENY / CORS allowlist / ValidationPipe / 全局过滤器+拦截器 / X-Request-Id / 优雅关闭+readiness 翻转 / bind 错误处理 / 畸形 JSON→400 BAD_REQUEST 的 Express 错误处理器）
- `app.module.ts` — 根模块
- `common/` — 响应拦截器（`{success,data}` 信封 + `@RawResponse` opt-out）、全局异常过滤器（错误码表，honors 显式 `code`，不泄露堆栈，Mongo 故障→DEPENDENCY_DOWN）、error-code 表、request-id 中间件、structured logger
- `config/` — fail-closed 环境校验（class-validator，无密钥默认值）+ AppConfigService（intOr 带下限）
- `health/` — raw `/health`（Express 直挂，前缀外）+ `/api/v1/health` liveness + `/api/v1/health/ready` 就绪探针
- `throttle/` — Mongo 后端限流存储（自定义 `generateKey` 存真实 tracker，TTL 索引）+ XFF guard
- `seed/` — 用户 seed（idempotent，E11000 swallowed）+ User schema

### Auth（`src/auth/`，SPEC §4）
- `auth.service.ts` — login（3 类限流 + bcrypt 枚举防护 + dummy-hash 定时常量）/ refresh（Origin 用 **ALLOWED_ORIGINS** + 原子 findOneAndUpdate 轮换 + 家系撤销 + 30d 绝对上限）/ logout（幂等）/ me（fresh findById，删除用户→INVALID_TOKEN）
- `jwt.strategy.ts` — pin `algorithms:['HS256']`, clockTolerance≤30s
- `jwt-auth.guard.ts` — `@Public()` 支持；alg-none/篡改→401 INVALID_TOKEN + WWW-Authenticate；**记 AUTH_INVALID_TOKEN 审计日志**
- `public.decorator.ts` / `current-user.decorator.ts`
- `refresh-token.schema.ts`（家系链 + TTL）/ `rate-limit.schema.ts`（多桶）
- `auth.controller.ts` — login/refresh/logout/me；cookie 属性 `HttpOnly; SameSite=Strict(prod)/Lax(dev); Secure(prod); Path=/api/v1/auth; 无 Domain`
- 6 类审计事件：`AUTH_LOGIN_SUCCESS/FAILURE`、`AUTH_TOKEN_REVOKED`、`AUTH_RATE_LIMITED`、`AUTH_ORIGIN_FORBIDDEN`、`AUTH_INVALID_TOKEN`（无原始 token / accessToken 泄漏）

### 测试（`test/`，23/23 全绿）
- `app.e2e-spec.ts` — 脚手架冒烟（信封/NOT_FOUND/request-id/raw health/identity）
- `integration.e2e-spec.ts` — 真 AppModule 接线（含路由冲突回归）
- `auth.e2e-spec.ts` — 15 个 Auth 测试（含 AC-13 ALLOWED_ORIGINS vs FRONTEND_ORIGIN 防回归）
- `setup-env.ts` — 测试 env（ALLOWED_ORIGINS 与 FRONTEND_ORIGIN 故意不同值，防 AC-13 回归）

---

## 本地开发怎么跑

```bash
cd /Users/simon/Documents/macmini/projects/Perlog   # 或你的 clone 路径
docker compose -f docker-compose.dev.yml up -d       # 起 Mongo 副本集
npm install
npm run build                                        # 零错误
npm run test:e2e                                     # 23/23 应全绿（连 docker Mongo）
npm run start:dev                                    # 起后端 :3001
```

`docker-compose.dev.yml` 起 mongo 单节点副本集 `rs0`，库名 `surong_dev`/`surong_test`，数据卷 `mongo-data`。

---

## 下一步（阶段 2c：业务模块）

按依赖顺序，每个域用 **Engineer↔Verifier 闭环**（Workflow 工具，参照 Auth 的实现方式）：
1. **Content**（SPEC §5）— content 单例（合并旧 content+about），公开 GET + admin PUT（深合并/PATCH 语义）
2. **Posts**（§6）— CRUD，公开 list/detail，admin 写；`source` 字段区分 github/manual
3. **Works**（§7）— CRUD + featured 切换（上限 8）
4. **Upload**（§8）— 图片上传阿里 OSS（ali-oss），保留 sharp 预处理，返回公共读 URL
5. **GitHub 同步**（§9）— 外部内容仓库 `SimonSU5/personal-site-content` → MongoDB **upsert**（不覆盖本地编辑）；webhook HMAC；PAT AES-256-GCM 加密 fail-closed

每个域：Engineer 按 SPEC 实现 + 写集成测试 → Verifier 跑测试 + 对照 §X.4 验收标准对抗性检查 → 不通过修复，最多 3 轮。

之后：阶段 2d（前端重构，在 surong-personal 仓库）→ 数据迁移 → 集成 e2e。

---

## 注意 / 风险
- 仓库现有明文 GitHub PAT（在 surong-personal 的 `.env.local`、`data/github-settings.json`）需轮换
- 前端（surong-personal）目前还是单体 Next.js（自带旧 API 路由读 data/*.json）；阶段 2d 才重构为调用本后端
- `data/*.json`（在 surong-personal）是迁移源，迁移脚本要从 `../surong-personal/data/` 读
