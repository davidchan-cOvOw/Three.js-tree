# Cloudflare Workers 全球部署方案（Aurora Particle Christmas Tree）

> 目标：把现有 Vite 纯前端项目原样搬到 Cloudflare 边缘网络，全球就近访问；
> **不改动任何前端业务逻辑**，只在构建/托管层增加配置，并额外提供 `/api/*` 轻量接口用于验证与后续扩展。

---

## 1. 架构与请求路径

采用 Cloudflare 官方推荐的 **Workers Static Assets**（Worker + 静态资源同源部署）方案，而不是 Pages：

```
浏览器
  │
  ├─ GET /                      → 边缘静态资源（dist/index.html）      不经过 Worker
  ├─ GET /assets/*.js|css       → 边缘静态资源（immutable 强缓存）     不经过 Worker
  ├─ GET /mediapipe/*.wasm|task → 边缘静态资源（7 天缓存，14.7MB wasm）不经过 Worker
  └─ GET /api/health|config     → Worker 代码（run_worker_first 匹配）
```

关键点：

- 静态资源请求由 Cloudflare 边缘直接返回，**不计入 Worker 请求数、不额外计费**，首屏与 38MB 的 MediaPipe 资源不会经过任何业务代码，性能与原来本地预览一致。
- 只有 `/api/*` 会进入 Worker，Worker 代码体积极小（约 4.4KB）。
- 单页应用刷新不会 404：`not_found_handling: single-page-application`。

---

## 2. 新增 / 修改的文件清单

| 文件 | 类型 | 作用 |
| --- | --- | --- |
| `wrangler.jsonc` | **新增** | Workers 部署配置：入口、静态资源目录、路由、变量、可观测性 |
| `worker/index.js` | **新增** | Worker 入口：`/api/health`、`/api/config`、静态资源兜底 |
| `public/_headers` | **新增** | 静态资源响应头（缓存策略、安全头、CORS），构建时复制到 `dist/_headers` |
| `package.json` | 修改 | 新增 `cf:dev` / `cf:deploy` / `cf:dry-run` / `cf:tail` / `cf:types` 脚本与 `wrangler` 开发依赖 |
| `.dev.vars.example` | **新增** | 本地调试用运行时变量模板（复制为 `.dev.vars`） |
| `.env.example` | **新增** | 构建期 `VITE_*` 变量模板（可选） |
| `.gitignore` | **新增** | 忽略 `dist/`、`.wrangler/`、`.dev.vars`、`.env*` |
| `.github/workflows/deploy.yml` | **新增** | push 到 `main` 自动构建 + 部署 + 健康检查 |

**前端源码 `src/**`、`index.html` 未做任何修改**，功能、交互、资源路径（`/mediapipe/...`）保持原样。

---

## 3. 前置准备

```bash
# 1) 依赖已装好（wrangler 4.173.1 已加入 devDependencies）
npm install

# 2) 登录 Cloudflare（浏览器授权，只需一次）
npx wrangler login

# 3) 确认账号与 zone
npx wrangler whoami
```

要求：Node ≥ 18（本项目实测 Node 22.23.4）、Cloudflare 账号（免费版即可跑通）、若要绑自有域名则该域名必须已托管在同一个 Cloudflare 账号下。

---

## 4. 配置详解：`wrangler.jsonc`

```jsonc
{
  "name": "aurora-christmas-tree",     // Worker 名称，也是 *.workers.dev 子域名前缀
  "main": "worker/index.js",           // Worker 入口
  "compatibility_date": "2026-12-01",  // 运行时行为版本，建议跟随当前日期
  "compatibility_flags": ["nodejs_compat"],

  "assets": {
    "directory": "./dist",                        // Vite 产物目录
    "binding": "ASSETS",                          // Worker 内 env.ASSETS.fetch()
    "html_handling": "auto-trailing-slash",       // /index.html ↔ / 自动归一
    "not_found_handling": "single-page-application", // 未命中返回 index.html（200）
    "run_worker_first": ["/api/*"]                // 只有 /api/* 进 Worker
  },

  "observability": { "enabled": true, "head_sampling_rate": 1 },
  "version_metadata": { "binding": "CF_VERSION_METADATA" }, // /api/health 返回 versionId

  "vars": {
    "APP_ENV": "production",
    "SITE_NAME": "Aurora Particle Christmas Tree",
    "ENABLE_GESTURE": "true",
    "ASSET_CACHE_TTL": "604800"
  }
}
```

字段说明（容易踩坑的三处）：

1. **`run_worker_first: ["/api/*"]`** —— 数组形式表示「只把这些路径交给 Worker」，其余走静态资源。若改成 `true`，所有请求都进 Worker（多一次调用、多一份计费），本方案不需要。
2. **`assets.directory` 必须已构建** —— `wrangler deploy` 不会自动跑 `vite build`，所以脚本里统一写成 `npm run build && wrangler deploy`。
3. **`not_found_handling`** —— 若设为 `none`，用户刷新 `/anything` 会得到 404；本项目单页，保持 `single-page-application`。

---

## 5. Worker 入口逻辑：`worker/index.js`

只做三件事，全部无第三方依赖、纯 Web 标准 API：

| 路由 | 方法 | 返回 |
| --- | --- | --- |
| `/api/health` | GET/HEAD | 服务名、`env`、`versionId`、`colo`（边缘节点）、`country`、时间戳 |
| `/api/config` | GET/HEAD | 公开运行时配置：`appEnv`、`siteName`、`features.gesture`、`assetCacheTtl` |
| `/api/*` 其他 | ANY | 405（非 GET/HEAD）或 404 JSON（未知接口） |
| 其余全部路径 | ANY | `env.ASSETS.fetch(request)` 透传静态资源 |

设计要点：

- **响应头统一装饰**：`no-store`（接口不缓存）、`nosniff`、`referrer-policy`；CORS 由 `ALLOWED_ORIGINS` 控制，默认不放开（仅同源）。
- **不吞异常**：`/api/*` 之外的请求一律透传，前端行为与本地完全一致。
- **`versionId`** 来自 `version_metadata` 绑定，部署后可用它确认「线上跑的是哪一次构建」，回滚时也能对照。
- **`colo`** 来自 `request.cf`，是验证「全球部署生效」最直接的证据（不同地区访问会看到不同节点码，如 `SJC` / `HKG` / `NRT`）。

`/api/config` 目前没有被前端调用（保持零改动），后续若要做「按环境开关手势入口」，在 `src/main.js` 里 `fetch('/api/config')` 即可，无需再动部署配置。

---

## 6. 域名解析与路由绑定

三种方式，按需选一种：

### 方式 A：自定义域名（推荐，HTTPS 自动签发与续期）

`wrangler.jsonc` 中取消注释：

```jsonc
"routes": [
  { "pattern": "tree.example.com", "custom_domain": true }
]
```

或直接命令行：

```bash
npx wrangler deploy
npx wrangler domains add tree.example.com   # 或在 Dashboard → Workers → Settings → Domains & Routes 添加
```

- 要求 `example.com` 已托管在同一个 Cloudflare 账号（NS 指向 Cloudflare）。
- 添加后 Cloudflare **自动创建/接管 DNS 记录**（无需手工加 CNAME），证书自动签发，通常 1–3 分钟生效。
- 根域（`example.com`）也可直接绑定，Cloudflare 会自动做 CNAME flattening。

### 方式 B：挂在已有域名的子路径（不动主域）

```jsonc
"routes": [
  { "pattern": "example.com/tree/*", "zone_name": "example.com" }
]
```

- 这是 **Route** 而不是 Custom Domain：`example.com` 的 DNS 记录必须已存在且开启橙云代理（Proxied）。
- 子路径模式下需要把 `assets.base_path` 设为 `"/tree/"`，并让 Vite 的 `base` 同步为 `/tree/`，否则 `/assets/*`、`/mediapipe/*` 的绝对路径会 404。**（本项目默认不启用此模式，避免改动前端资源路径）**

### 方式 C：先用免费 `workers.dev` 子域名验证

不做任何配置，部署后即可访问 `https://aurora-christmas-tree.<你的子域>.workers.dev`。
建议先用它跑通全流程，再绑自有域名。

### DNS 与证书要点

| 项目 | 说明 |
| --- | --- |
| DNS 记录 | Custom Domain 由 Cloudflare 自动维护；Route 模式需你手工保证记录存在并开启代理 |
| 证书 | 自动签发 + 自动续期，无需上传 |
| HTTPS | **摄像头（getUserMedia）只在 HTTPS 或 localhost 下可用**，`workers.dev` 与自有域名都满足 |
| 重定向 | 如需 `http → https`、`www → 裸域`，在 Cloudflare Dashboard → Rules → Redirect Rules 配置，不必写进 Worker |

---

## 7. 环境变量配置

分三层，互不冲突：

### 7.1 运行时非敏感变量（`wrangler.jsonc` 的 `vars`）

线上生效，Worker 内以 `env.XXX` 读取。当前已配置：

| 变量 | 默认值 | 用途 |
| --- | --- | --- |
| `APP_ENV` | `production` | 环境标识，`/api/health` 与 `/api/config` 返回 |
| `SITE_NAME` | `Aurora Particle Christmas Tree` | 服务名 |
| `ENABLE_GESTURE` | `true` | 手势功能开关（`false` 时 `/api/config` 返回 `features.gesture=false`） |
| `ASSET_CACHE_TTL` | `604800` | 静态资源缓存秒数（仅作配置下发，实际以 `_headers` 为准） |
| `ALLOWED_ORIGINS` | 未设置 | 跨域白名单，逗号分隔；`*` 为全放行；留空=仅同源 |

也可在 Dashboard → Workers → Settings → Variables and Secrets 里改（改完需重新部署或即时生效，视版本策略而定）。

### 7.2 敏感变量（Secrets）

```bash
npx wrangler secret put ANALYTICS_TOKEN      # 交互式输入，值不会落到仓库
npx wrangler secret list
npx wrangler secret delete ANALYTICS_TOKEN
```

Secret 与 `vars` 在 Worker 里同样以 `env.NAME` 读取，区别是加密存储、不显示明文、`wrangler.jsonc` 里不出现。

### 7.3 本地调试变量（`.dev.vars`）

```bash
cp .dev.vars.example .dev.vars
```

`wrangler dev` 会自动加载 `.dev.vars`（优先级高于 `wrangler.jsonc` 的 `vars`），该文件已被 `.gitignore` 忽略。

### 7.4 构建期变量（`VITE_*`）

前端代码里 `import.meta.env.VITE_*` 是**构建时内联**的，必须写在 `.env.production` / `.env.local` 或 CI 环境变量里，**改了要重新构建**；这类值会进 bundle，禁止放密钥。

```bash
cp .env.example .env.production
```

---

## 8. 本地调试

```bash
# A) 纯前端热更新（保持原有开发体验，与 Cloudflare 无关）
npm run dev            # http://localhost:5173

# B) 模拟线上环境（构建产物 + Workers 运行时 + _headers 生效）
npm run cf:dev         # 先 build，再 wrangler dev，默认 http://localhost:8787
```

`cf:dev` 会打印 `✨ Parsed 5 valid header rules`，表示 `_headers` 已被正确解析。自检命令：

```bash
curl -s http://127.0.0.1:8787/api/health
curl -s http://127.0.0.1:8787/api/config
curl -sI http://127.0.0.1:8787/ | grep -i cache-control          # max-age=0, must-revalidate
curl -sI http://127.0.0.1:8787/assets/index-*.js | grep -i cache-control   # immutable
curl -sI http://127.0.0.1:8787/mediapipe/wasm/vision_wasm_internal.wasm    # application/wasm
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8787/any/route   # 200（SPA 回退）
```

不登录也能跑 `wrangler dev`（本地模式），只有 `deploy` 需要登录。

---

## 9. 上线步骤

```bash
# 0) 校验（不产生线上变更，仅打包 + 检查配置与绑定）
npm run cf:dry-run

# 1) 首次部署
npx wrangler login
npm run cf:deploy

# 2) 后续每次发布
npm run cf:deploy        # 等价于 npm run build && wrangler deploy
```

部署输出会给出 `https://aurora-christmas-tree.<子域>.workers.dev` 与本次 `Version ID`。

### CI 自动部署

`.github/workflows/deploy.yml` 已就绪，只需在 GitHub 仓库配置：

| 类型 | 名称 | 值 |
| --- | --- | --- |
| Secret | `CLOUDFLARE_API_TOKEN` | Dashboard → My Profile → API Tokens → 模板「Edit Cloudflare Workers」 |
| Secret | `CLOUDFLARE_ACCOUNT_ID` | Dashboard 首页右侧 Account ID |
| Variable | `SITE_HOST` | 例如 `tree.example.com`（用于部署后健康检查） |
| Variable | `VITE_SITE_URL` | 可选，构建期变量 |

推送 `main` 即触发「装依赖 → 构建 → 部署 → 健康检查」。

### 灰度与回滚

```bash
npx wrangler versions upload                 # 上传一个不接流量的版本，拿到 Preview URL
npx wrangler deployments list                # 查看历史部署与版本 ID
npx wrangler rollback [version-id]           # 回滚到指定版本（不带参数则回到上一版）
```

---

## 10. 上线验证清单

| # | 检查项 | 命令 / 方式 | 期望 |
| --- | --- | --- | --- |
| 1 | 健康检查 | `curl -s https://<域名>/api/health` | `status: ok`，`env: production`，`versionId` 与部署输出一致 |
| 2 | 全球节点 | 从不同地区/网络访问 `/api/health`，或 `curl -s https://<域名>/api/health \| grep colo` | `colo` 随访问地变化（如 `HKG` / `NRT` / `SJC`） |
| 3 | 首页 | 浏览器打开 `https://<域名>/` | 圣诞树、极光、左侧代码、底部 HUD 全部正常 |
| 4 | 静态缓存 | `curl -sI https://<域名>/assets/index-*.js` | `cache-control: public, max-age=31536000, immutable`，`cf-cache-status: HIT` |
| 5 | wasm MIME | `curl -sI https://<域名>/mediapipe/wasm/vision_wasm_internal.wasm` | `content-type: application/wasm`、`content-length: 14754812` |
| 6 | SPA 回退 | `curl -o /dev/null -w "%{http_code}" https://<域名>/whatever` | `200` |
| 7 | 安全头 | `curl -sI https://<域名>/` | 含 `x-content-type-options`、`referrer-policy`、`permissions-policy` |
| 8 | 手势功能 | 点「手势聚散」，允许摄像头 | 状态依次为「正在加载本地手势模型…」→「正在请求摄像头权限…」→ 识别画面；模型 7.8MB + wasm 14.7MB 从边缘加载 |
| 9 | 互动小游戏 | 点「星愿互动」 | 60s 倒计时、得分、结算卡片正常 |
| 10 | 音频 | 首次点击画面 | 背景音乐正常解锁播放 |
| 11 | 移动端 | 手机浏览器访问 | 布局正常、摄像头权限可授予（需 HTTPS） |
| 12 | 错误观测 | `npx wrangler tail` | 无 5xx、无未捕获异常 |

第 3、8、9、10 项已在本地 `wrangler dev` 环境实测通过（渲染、HUD、MediaPipe 模型加载均正常，无需额外的 COOP/COEP 头）。

---

## 11. 限额与注意事项

| 项目 | 限制 | 本项目情况 |
| --- | --- | --- |
| 单个静态文件 | 25 MiB | 最大 `vision_wasm_internal.wasm` 14.7 MiB ✅ |
| 静态文件数量 | 免费 20,000 个 / 付费 100,000 个 | 9 个文件 ✅ |
| 静态资源请求 | **免费且不限量** | 38MB 资源全走静态，不消耗 Worker 配额 |
| Worker 请求 | 免费 100,000 次/天 | 仅 `/api/*` 计入，可忽略 |
| 单次上传体积 | Worker 脚本上限 3 MiB（免费）/ 10 MiB（付费） | 4.4 KiB ✅ |
| CPU 时间 | 免费 10ms/请求 | 接口只做 JSON 序列化 ✅ |

其他注意点：

- **摄像头必须 HTTPS**：`workers.dev` 与自有域名都满足；本地 `localhost` 例外。
- **首次访问较慢**：`/mediapipe/*` 首次冷启动要拉 14.7MB wasm + 7.8MB 模型，已设 7 天缓存；如需更快可后续把模型迁到 R2 + 自定义域名，或加 `?v=` 版本号做长缓存。
- **代理环境**：若本机有 `HTTP_PROXY`，wrangler 会打印 `Proxy environment variables detected`，属正常提示。
- **Windows 构建小坑**：若 `vite build` 清空 `dist` 时报删除失败（沙箱/杀软拦截 `rm`），先手动清空 `dist` 再构建即可，与 Cloudflare 无关。
- **COOP/COEP 备用方案**：本方案实测 MediaPipe 无需跨源隔离。若未来升级 MediaPipe 版本后出现 `SharedArrayBuffer is not defined`，在 `public/_headers` 的 `/*` 段加：
  ```
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Embedder-Policy: require-corp
  ```
  同时给 Google Fonts 的 `<link>` 加 `crossorigin` 属性，否则字体会被 COEP 拦截。

---

## 12. 排错速查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 部署报 `Could not find assets directory ./dist` | 没构建就部署 | 用 `npm run cf:deploy`（内含 build） |
| 页面 404 / 白屏，控制台报 `/assets/xxx.js` 404 | `assets.directory` 指错，或用了子路径模式但没设 `base_path` / Vite `base` | 检查 `wrangler.jsonc` 与 `vite.config` 的 base |
| `/api/*` 返回静态首页 | `run_worker_first` 未包含该路径 | 保持 `["/api/*"]`，或改成 `true` 调试 |
| 刷新子路由 404 | `not_found_handling` 为 `none` | 改为 `single-page-application` |
| wasm 加载失败 / MIME 报错 | 静态资源被错误 MIME 覆盖 | 确认 `_headers` 未给 `.wasm` 写 `content-type`；边缘默认返回 `application/wasm` |
| 摄像头无权限 | 非 HTTPS 或浏览器策略 | 用 HTTPS 域名；`Permissions-Policy` 已含 `camera=(self)` |
| 部署后仍是旧页面 | HTML 被缓存 | 已设 `max-age=0, must-revalidate`；仍异常时清 CDN 缓存（Dashboard → Caching → Purge） |
| `wrangler login` 卡住 | 代理/防火墙 | 改用 `CLOUDFLARE_API_TOKEN` 环境变量部署 |
