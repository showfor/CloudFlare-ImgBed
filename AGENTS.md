# AGENTS.md — CloudFlare-ImgBed

> 工作区契约：[`../../AGENTS.md`](../../AGENTS.md)（铁律）· 资产索引：[`../../PROJECTS.md`](../../PROJECTS.md)
> 本文件只写**本项目特有**的内容：怎么跑、怎么验证、红线。

## 这是什么
个人图床与静态资源托管服务（Cloudflare Pages / Workers + KV + R2）。
**这是上游 fork**：`upstream` = `MarSeventh/CloudFlare-ImgBed`，`origin` = 自有私有仓库。

## 怎么跑 / 怎么验证
- 测试：`npm test`（mocha）
- 本地起服务：`npm run start`（`wrangler pages dev`，带 `img_url` KV 与 `img_r2` R2 绑定，端口 8080）
- 端到端：`npm run ci-test`（起服务 + 等待 8080 就绪 + 跑 mocha）
- 部署 Worker：`npm run deploy:worker`
- 验证：改动后至少跑 `npm test`；涉及绑定或路由时跑 `npm run ci-test`。

## 红线
- **不要修改上游跟踪的文件**（工作区契约第 5 条）。本地定制必须单独 commit 存证，`git pull upstream` 前先确认本地改动清单。
- `frontend-dist/`、`deploy/` 是上游的产物/部署目录，**不要手改**；前端改动走上游的构建流程。
- 上游同步工作流 `sync-upstream.yml` 的坑（2026-10-01 记录）：
  - `permissions:` **只接受固定 scope 列表**（`actions`/`contents`/`issues`/`pull-requests`/`security-events`…）。写入不存在的键（例如 `workflows`）会让 GitHub **直接拒绝整个 workflow** —— 表现为每次推送都产生一个 0 job 的 `No jobs were run` 失败邮件，并且**每日 schedule 静默停摆**。2026-09-01 曾因此停摆整整一个月（fork 落后上游 21 个提交），2026-10-01 移除该键后恢复正常注册。
  - `GITHUB_TOKEN` **无权推送 workflow 文件的改动**，这一点无法用 `permissions:` 授予：同步遇到上游改了 `.github/workflows/**` 就会被拒。需要时在 GitHub 页面手动 **Sync fork**，或改用带 `workflow` scope 的 PAT 存为 secret。
  - `frontend-dist/index.html` **定制冲突（已于 2026-10-03 根治）**：此前若在 git 中手改 `index.html` 注入 Notion 主题，上游每次发版重新构建产生新 chunk hash 时，Actions 的自动 merge 必定在单行 HTML 产生内容冲突并报错发邮件。现已重构为通过 Cloudflare Pages 原生根中间件 [`functions/_middleware.js`](./functions/_middleware.js) 配合 `HTMLRewriter` 在边缘运行时动态注入 Notion CSS、字体与标题，`frontend-dist/` 下的全部静态文件保持 100% 紧跟上游，使每日自动定时同步 `sync-upstream.yml` 彻底保持 0 冲突。
  - `functions/utils/storage/webdavAPI.js` **3xx 重定向冲突（2026-10-14 起连挂 11 天，2026-10-25 修复）**：本地在 `d29bdc4` 给该文件打了 `redirect: 'follow'` 补丁（修 WebDAV 上传遇 3xx 失败），上游 `21e43a7`（2026-10-13）用 `davFetch()` **对同一批代码行**做了同问题的更严格实现（手工跟随、保留方法与请求体、303 降级 GET、跨主机剥离认证、5 跳上限），于是每日同步必冲突。**处置原则：同类问题出现时让位上游实现，只保留与上游不重叠的本地定制。** 本次保留的两处定制：MKCOL 容错（状态码异常/抛错仅 `console.warn`，不中断 PUT）与 PUT 显式 `Content-Length`（`body.size`）。今后若再动这个文件，先把本地定制压到最小并与上游改动行错开，否则会重演每日失败。
  - `functions/_middleware.js` **同名新增与 `deploy/worker/index.js` 冲突（2026-10-29 起失败，2026-11-06 修复）**：上游在 `b2fb049`（2026-10-28）也首次新增了 `functions/_middleware.js`（写入 `context.env.SERVER_RUNTIME`）并重新生成了 `deploy/worker/index.js`（引入 `mw_root`），同时在 `b07c53f` 修改了 `.github/workflows/deploy-worker.yml`。已将上游 `SERVER_RUNTIME` 标记与本地 `HTMLRewriter` Notion 主题注入合并于同一 `onRequest`，并将 `deploy/worker/index.js` 完全对齐上游（0 差异）。
  - `functions/_middleware.js` **项目响应头合并冲突 + workflow 变更阻断（2026-11-22 起连挂 8 天，2026-11-29 修复）**：上游在 `d1c9d8e`（PR #794，2026-11-21）改写 `functions/_middleware.js` 引入 `withProjectHeaders(await context.next())`，与本地 Notion `HTMLRewriter` 注入同一行冲突；11-24 起上游又在 `b902615`..`cfcd5d9` 修改/新增了 `.github/workflows/*`（`GITHUB_TOKEN` 无权推送）。已合并上游 `cfcd5d9`（v2.7.9），在 `functions/_middleware.js` 中先套 `withProjectHeaders` 再对 `text/html` 注入 Notion 主题，本地 SSH 推送带过 workflow 变更。
  - **浅克隆伪冲突 + `_middleware.js`/`webdavAPI.js` 冲突 + workflow 变更（2026-12-23 起连挂 4 天，2026-12-26 修复）**：旧版 `aormsby/Fork-Sync-With-Upstream-action@v3.4` 使用 `shallow_since: 1 month ago` 导致合并基线失效、对未改动文件报出大量伪冲突（上游已于 PR #820 / `cb11ed0` 改用原生 `git fetch` + `git merge`）；同时存在两处真实冲突——`functions/_middleware.js`（上游 PR #812 引入 `injectAssetCdnHtml`）与 `functions/utils/storage/webdavAPI.js`（上游重构 `ensureDirectory` 批量去重/配额、`makeDirectory` 及 `MOVE` `error.status`），且上游修改了 `.github/workflows/*`。已合并上游 `77c6e1f`（v2.8.0+）：`_middleware.js` 按 `injectAssetCdnHtml` → `withProjectHeaders` → Notion `HTMLRewriter` 串联；`webdavAPI.js` 采纳上游批量逻辑与异常格式，将 MKCOL 容错下沉至 `makeDirectory` 并保留 PUT `Content-Length`；本地 SSH 推送同步新版原生 git `sync-upstream.yml`。
  - **2026-12-26 根治决策（已禁用自动同步）**：由于 `GITHUB_TOKEN` 无法推送 `.github/workflows/**` 变更且本地存在 3 处上游文件定制（`functions/_middleware.js`、`functions/utils/storage/webdavAPI.js`、`functions/upload/index.js`），已在 GitHub 侧通过 `gh workflow disable sync-upstream.yml` 将 `Upstream Sync` 设为 `disabled_manually`（不改动上游 workflow 文件，避免产生额外冲突）。后续需要升级上游版本时，改为本地按需手动同步：`git fetch upstream && git merge upstream/main` → 核对上述 3 处定制 → 跑 `npm test && npm run test:registry && npm run test:server` → SSH 推送 `origin/main`。
