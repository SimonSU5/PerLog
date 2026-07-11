# PerLog 后端 — Agent 开发指南

本仓库是 surong-personal 个人站的**后端**（NestJS 16 + TypeScript + MongoDB/Mongoose + JWT）。
前端在隔壁仓库 `../surong-personal`（Next.js）。

## 上手必读（按顺序）

1. **`docs/HANDOFF.md`** — 30 秒进入状态（当前进度、怎么跑、方法论、已修过的坑）
2. **`docs/PROGRESS.md`** — 详细进度表
3. **`docs/spec/SPEC.md`** — **一切需求和契约的 single source of truth**。实现任何东西前先读对应章节（§2 横切 / §3 脚手架 / §4 Auth / §5 Content / §6 Posts / §7 Works / §8 Upload / §9 GitHub / §10 前端 / §13 已确认决策——不要重新讨论 §13）。

## 这不是你记忆里的 NestJS

NestJS 16 / Mongoose 8 / @nestjs/throttler v6 都有破坏性变更，和训练数据里的旧 API 可能不同。
写代码前**先读 `node_modules/<pkg>/` 下的类型定义**确认 API 真实形态，留意 deprecation。
已知踩坑（详见 HANDOFF.md「不要踩的坑」）：
- `@nestjs/throttler` v6 的 `ThrottlerStorage` 是 **symbol token 不是类**，store 用 `implements` 不是 `extends`；默认 key 是 sha256 哈希，要自定义 `generateKey` 才存真实 tracker。
- Mongoose 8 + 字符串主键 schema 要用 `@Prop` + `declare _id`，不能塞进 `@Schema({_id:String})`。
- raw 路由挂在前缀外时直接挂 Express，别用 `setGlobalPrefix({exclude})`（会和同名控制器撞）。

## 开发约定

- **方法**：Loop Engineering——每个域用 Engineer↔Verifier 闭环（Workflow 工具），Engineer 按 SPEC 实现+写测试，Verifier 跑测试+对照 §X.4 验收标准对抗性检查，最多 3 轮。
- **复用基建，别重造**：响应信封（控制器 `return data` 即可）、错误（`throw new HttpException({code,message,details}, status)`）、配置（`AppConfigService` getter，不读 process.env）、鉴权（`@Public()` / `@CurrentUser()`）、限流（全局 Mongo 节流器）。
- **TypeScript strict**，`npm run build` 零错误；`npm run test:e2e` 全绿才能交付。
- **提交**：直接 push `main`；commit 末尾加 `Co-Authored-By: Claude <noreply@anthropic.com>`。

## 本地跑

```bash
docker compose -f docker-compose.dev.yml up -d   # Mongo 副本集 rs0
npm install
npm run build && npm run test:e2e                # 23/23 应全绿
npm run start:dev                                # :3001
```
