# Windows 11 源码部署 RSSHub

> 适用版本：仓库 master 分支，Node.js 24.x，pnpm 10.33.x。
> 目标：在 Windows 11 上不依赖 Docker、不依赖远程实例，直接以源码方式跑起本地 RSSHub，作为内网/局域网内的 RSS 网关。

---

## 1. 为什么选源码而不是 Docker

| 场景                 | 推荐方式                                 |
| -------------------- | ---------------------------------------- |
| 本地开发/调试路由    | **源码**（`pnpm dev` 热重载，秒级反馈）  |
| 一次性自用，不改代码 | Docker（`docker run` 一行）              |
| 线上 7×24 服务       | Docker Compose（含 redis + browserless） |
| 嵌入到现有 Node 服务 | `pnpm build:lib` 后 `import 'rsshub'`    |

`package.json` 中 `dev` 脚本直接通过 `tsx watch lib/index.ts` 运行 TypeScript 源码，**不需要预编译**，对调试单条路由非常友好。

---

## 2. 系统先决条件

### 2.1 Node.js 24（必装）

`package.json` 的 `engines` 字段要求：

```json
"engines": { "node": "^22.20.0 || ^24" }
```

下载 [Node.js v24 LTS](https://nodejs.org/) Windows Installer (x64)，一路下一步即可。验证：

```powershell
node -v   # 期望 v24.x.x（或 >= 22.20.0）
```

### 2.2 pnpm 10.33（必装）

仓库锁定了 `packageManager: pnpm@10.33.2`，必须用 pnpm，不能用 npm 或 yarn 安装依赖（会破坏 `pnpm-lock.yaml` 与 patch）。

**首选：管理员 PowerShell** 跑一次：

```powershell
corepack enable
corepack prepare pnpm@10.33.2 --activate
```

跑完关掉管理员窗口，**回普通终端**用 `pnpm`。

> ⚠️ 普通终端跑 `corepack enable` 会报：
> `EPERM: operation not permitted, open 'C:\Program Files\nodejs\pnpm'`
> 因为 corepack 要在 `C:\Program Files\nodejs\` 写 shim。

**备选：装到用户目录（不要管理员）**

```powershell
$shimDir = "$env:LOCALAPPDATA\corepack\bin"
New-Item -ItemType Directory -Force -Path $shimDir | Out-Null
corepack enable --install-directory $shimDir
corepack prepare pnpm@10.33.2 --activate --install-directory $shimDir
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path", "User") + ";$shimDir",
    "User"
)
# 关闭并重开 PowerShell
```

验证：

```powershell
pnpm -v   # 期望 10.33.2
```

### 2.3 启用开发者模式（强烈建议）

pnpm 在 Windows 上重度依赖**符号链接**（`node_modules/.pnpm` 内大量 symlink）。未启用开发者模式时会降级为复制，导致 `node_modules` 体积翻倍 + 安装耗时翻倍。

**设置 → 系统 → 开发者选项 → 开发人员模式 → 开**

### 2.4 启用长路径（建议）

pnpm 的层级 + 部分 npm 包路径长，常超过传统 260 字符上限。以**管理员**身份运行 PowerShell：

```powershell
New-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\FileSystem" `
    -Name "LongPathsEnabled" -Value 1 -PropertyType DWORD -Force

git config --global core.longpaths true
```

修改后**重启**或重新登录 Windows 才完全生效。

### 2.5 Git（仅克隆/更新需要）

```powershell
git --version
```

---

## 3. 安装步骤

### 3.1 拉代码

如果你已经有 `external\RSSHub`，跳过此步。

```powershell
git clone https://github.com/DIYgod/RSSHub.git external\RSSHub
```

### 3.2 跳过 Playwright 浏览器下载（先跳过，后面按需装）

绝大多数路由不需要无头浏览器，先跳过 ~170 MB 的 Chromium 下载可加速首次安装：

```powershell
$env:PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD = "1"
```

> **PowerShell 当前会话有效**。要永久生效，加到 `$PROFILE` 或系统环境变量。

### 3.3 安装依赖

```powershell
# cwd: external\RSSHub
pnpm install --frozen-lockfile
```

预计 3–8 分钟，下载量约 500 MB。如果在国内网络卡顿，临时切镜像：

```powershell
pnpm config set registry https://registry.npmmirror.com
pnpm install --frozen-lockfile
# 装完后改回官方源
pnpm config set registry https://registry.npmjs.org
```

### 3.4 启动开发服务器

```powershell
pnpm run dev
```

成功标志（终端日志）：

```
Listening on http://[::]:1200
```

监听端口 `1200`，文件保存自动重启。**Ctrl+C** 停止。

### 3.5 验证

浏览器或 curl 访问：

| URL                                     | 含义                           |
| --------------------------------------- | ------------------------------ |
| `http://127.0.0.1:1200/`                | 文档首页（HTML）               |
| `http://127.0.0.1:1200/healthz`         | 健康检查，返回 `RSSHub`        |
| `http://127.0.0.1:1200/test/1`          | 内置测试路由，返回 1 条假新闻  |
| `http://127.0.0.1:1200/hackernews/best` | Hacker News 精华，纯 HTTP 抓取 |
| `http://127.0.0.1:1200/gamersky/news`   | 游民星空头条                   |

返回 XML/Atom 即视为成功。

---

## 4. 生产模式（可选）

`dev` 是热重载、TypeScript 直跑，性能不及生产模式。要上生产：

```powershell
pnpm run build           # 产出 dist/
pnpm run start           # 等价于 NODE_ENV=production node dist/index.mjs
```

或用 [pm2](https://pm2.keymetrics.io/) 守护：

```powershell
npm i -g pm2
pm2 start "pnpm run start" --name rsshub
pm2 save
pm2 startup     # 安装开机自启（按提示操作）
```

---

## 5. 配置（`.env`）

在 `external\RSSHub\.env`（已在 `.gitignore` 中）写入：

```env
# ========= 网络 =========
PORT=1200
LISTEN_INADDR_ANY=true       # 默认 true，允许局域网访问；只想本机用就设 false
REQUEST_TIMEOUT=30000

# ========= 缓存 =========
CACHE_TYPE=memory            # memory | redis | http；空字符串=禁用缓存
CACHE_EXPIRE=300             # 路由缓存秒数（默认 5 分钟）
CACHE_CONTENT_EXPIRE=3600    # 不变内容缓存秒数（默认 1 小时）
MEMORY_MAX=256               # memory 模式最大条目数（默认 2^8=256）

# ========= 日志 =========
LOGGER_LEVEL=info            # debug | info | warn | error
DEBUG_INFO=true              # 暴露 /debug 端点

# ========= 访问控制（暴露公网才需要） =========
# ACCESS_KEY=your-secret-here
```

完整字段定义见 `lib/config.ts:1-200` 的 `ConfigEnvKeys` 联合类型。

---

## 6. CACHE_TYPE=memory vs Redis

RSSHub 内部对**两类对象**做缓存：

1. **路由结果**（整张 RSS XML）—— 由 `CACHE_EXPIRE` 控制（默认 300 s）。
2. **不变内容**（详情页正文等被 `cache.tryGet()` 显式包起来的二级请求）—— 由 `CACHE_CONTENT_EXPIRE` 控制（默认 3600 s）。

### 6.1 `memory` 模式特性

- **底层**：[`lru-cache`](https://github.com/isaacs/node-lru-cache)，`MEMORY_MAX=256` 条上限；超出按 LRU 淘汰。
- **零配置**：默认值，开箱即用。
- **进程级**：缓存仅存在于 RSSHub 这一个 Node 进程的堆内存。

### 6.2 `memory` 模式的影响

| 维度                        | memory 表现                                  | redis 表现                      |
| --------------------------- | -------------------------------------------- | ------------------------------- |
| **进程重启**                | 缓存全部丢失，重启后第一波请求都会击穿到源站 | 缓存保留，命中率高              |
| **多实例（PM2 cluster）**   | 各 worker 各持一份，缓存不共享，命中率打折   | 共享，命中率与单实例一致        |
| **容量上限**                | 默认仅 256 条；订阅多就不停淘汰              | Redis 内存为限，可几万条        |
| **内存占用**                | 进入 Node 堆，每条 RSS XML 几 KB–几十 KB     | 进 Redis 单独进程，不占 Node 堆 |
| **OOM 风险**                | 大订阅量 + 大 RSS 时可能涨到几百 MB          | 隔离                            |
| **命中率（自用 1 人）**     | 通常足够                                     | 收益不大                        |
| **命中率（多人/多客户端）** | 低；客户端轮询节奏不同时容易 miss            | 显著提升                        |
| **跨次启动**                | 每次重启都要重新抓所有源                     | 平滑                            |
| **故障恢复**                | 进程崩溃 = 缓存清空                          | 不影响                          |
| **依赖**                    | 无                                           | 需运行 Redis 服务（额外进程）   |

### 6.3 经验法则

- **本地一个人用、订阅 < 30 条** → `memory` 完全够用，不必折腾 Redis。
- **后台跑做爬虫源、订阅 > 100 条** → 把 `MEMORY_MAX` 调到 1024 或换 Redis。
- **`pnpm dev` 调试** → 必然 `memory`（重启即清空，便于看真实抓取行为）。
- **PM2 cluster / 多副本** → 必须 Redis 才能共享缓存。

### 6.4 切换到 Redis（参考）

Windows 上跑 Redis 最简单的方式是 [Memurai](https://www.memurai.com/) 或 WSL2 里 `apt install redis-server`，然后：

```env
CACHE_TYPE=redis
REDIS_URL=redis://127.0.0.1:6379/
```

---

## 7. 启用 `requirePuppeteer: true` 路由

仓库内约 **80+ 条路由**标记了 `requirePuppeteer: true`（搜索 `lib/routes/**/*.ts` 即可），代表它们必须通过无头浏览器抓取（目标站重 JS 渲染、强反爬）。常见的有：

- LinkedIn `/linkedin/posts/:company_id`
- 抖音 `/douyin/user/:uid`、`/douyin/live/:rid`
- iwara `/iwara/ranking`、`/iwara/subscriptions/:id`
- Picuki/Instagram 相关
- JavDB / JavTrailers
- 部分政府/学校公告页面

> 实际上 RSSHub 已统一使用 **Playwright**，`puppeteer.ts` 只是 re-export 自 `playwright.ts`。所以"装 Puppeteer"等价于"装 Playwright + Chromium"。

### 7.1 三种启用方案

#### 方案 A：本地 Chromium（最常用）

让 Playwright 自带的 Chromium 在 Windows 本地跑：

```powershell
# 在 external\RSSHub 目录
pnpm exec playwright install chromium
```

下载 ~170 MB，落到 `%LOCALAPPDATA%\ms-playwright\chromium-XXXX\`。

无需额外配置 `.env`，启动 RSSHub 后那 80+ 条路由就能用了。

> Windows 本机跑 Chromium **不需要**像 Linux 那样装 `libnss3`、`libxkbcommon0` 等系统库（Dockerfile 第 141–146 行那一长串只针对 Debian）。Windows 自带组件足够。

#### 方案 B：复用系统已有 Chrome / Edge

省 170 MB 磁盘，复用本机的 Chrome/Edge 二进制：

```env
# .env
CHROMIUM_EXECUTABLE_PATH=C:\Program Files\Google\Chrome\Application\chrome.exe
# 或 Edge
# CHROMIUM_EXECUTABLE_PATH=C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe
```

注意：

- 路径中**不要**加引号；`.env` 整行就是值。
- Edge 兼容性总体可，但偶尔行为与 Chromium 有差异。
- 浏览器版本太旧（< 行业过去 6 个月）可能被 Playwright 拒绝。

源码处理逻辑：`lib/utils/playwright.ts:100` —— `executablePath: config.chromiumExecutablePath || undefined`。

#### 方案 C：远程 Browserless

如果有另一台机器跑 [browserless/chrome](https://github.com/browserless/chrome)：

```env
PLAYWRIGHT_WS_ENDPOINT=ws://192.168.1.100:3000
```

本机就不必装 Chromium，启动也更快。`docker-compose.yml` 默认就是这种结构。

### 7.2 验证

启动 RSSHub 后请求一条 puppeteer 路由：

```powershell
curl http://127.0.0.1:1200/test/puppeteer
# 或任一已知 requirePuppeteer:true 路由
```

观察日志应有 `playwright` / `chromium launched` 字样。如果报 `browserType.launch: Executable doesn't exist`，说明 Chromium 没装好或 `CHROMIUM_EXECUTABLE_PATH` 路径错。

### 7.3 资源消耗参考

每个 Chromium 实例会驻留约 30 s（`scheduleClose` 默认 timeout 30000 ms）然后关闭。冷启 + 加载页面通常 **3–8 秒**，比纯 HTTP 路由（< 1 秒）慢一个量级。

| 指标         | 值                           |
| ------------ | ---------------------------- |
| 单次冷启耗时 | 3–8 s                        |
| 单次内存峰值 | 200–400 MB                   |
| 默认空闲关闭 | 30 s                         |
| 并发上限     | 受机器内存限制，建议同时 ≤ 3 |

如果机器只有 8 GB 内存且要跑很多 puppeteer 路由，考虑把这些路由的 `CACHE_EXPIRE` 调大到 600–1800 秒减少触发次数。

---

## 8. 常见故障排查

| 现象                                      | 原因                                | 解决                                               |
| ----------------------------------------- | ----------------------------------- | -------------------------------------------------- |
| `pnpm install` 卡 `playwright`            | 默认会下载 Chromium                 | 设 `PLAYWRIGHT_SKIP_BROWSER_DOWNLOAD=1` 或科学网络 |
| `EPERM: operation not permitted, symlink` | 未启用开发者模式                    | 见 §2.3                                            |
| `path too long`                           | 长路径未启用                        | 见 §2.4                                            |
| 端口 1200 被占                            | 其他进程占用                        | `.env` 改 `PORT=1201`                              |
| 启动报 `Cannot find module ...`           | 改了 `lib/routes/` 后没重启或 build | 重新 `pnpm dev`，或 `pnpm build:routes`            |
| Chromium 启动失败                         | 没装或路径错                        | 见 §7.1                                            |
| 路由 502/empty                            | 源站反爬，确实需要 puppeteer        | 检查路由源码是否 `requirePuppeteer:true`，确保已装 |
| 内存持续上涨                              | `MEMORY_MAX` 太大 / 大 RSS 文档堆积 | 调小 `MEMORY_MAX`，或换 Redis                      |

---

## 9. 升级与回滚

```powershell
git fetch
git pull origin master
pnpm install --frozen-lockfile      # 跟随 lockfile 变更
pnpm run dev                         # 或重启 pm2
```

回滚到指定提交：

```powershell
git checkout <commit-sha>
pnpm install --frozen-lockfile
```

---

## 10. 与本仓库其他模块对接

本仓库内的 `external\infohub\crawler\` 抓取流程默认走 `rsshub.app`，受 Cloudflare Turnstile 拦截。把它指向本地实例可彻底绕过 CF：

```env
# external/infohub/crawler/.env （或对应配置）
RSSHUB_BASE_URL=http://127.0.0.1:1200
```

详细背景参见 `external\infohub\crawler\docs\005.rsshub-introduction.md`。

---

## 参考资料

- 官方文档：<https://docs.rsshub.app/deploy/>
- `package.json` —— 脚本与依赖锁定
- `lib/config.ts` —— 全部环境变量定义
- `lib/utils/playwright.ts` —— 浏览器启动逻辑
- `Dockerfile` —— 生产镜像构建参考
- `.devcontainer/devcontainer.json` —— 官方推荐的容器化开发环境
