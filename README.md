# 二次元官方发布页与主导航枢纽

基于 **Astro** 构建的现代化静态发布页与主导航落地页系统，支持通过配置文件与 **Cloudflare Pages** 环境变量快速定制站点内容，并零成本部署上线。

✨ **核心特性**：
- **静态零服务端架构**：构建产物为纯静态文件，完美适配 **Cloudflare Pages**（全球 Anycast CDN 加速、自带防 DDoS 与免费 SSL）。
- **配置驱动架构 (Config-Driven)**：页面视觉与业务数据彻底解耦，调整产品卡片、备用线路或开启/关闭广告位，只需编辑 `src/config/site.ts` 配置文件，无需修改排版代码。
- **现代化暗黑二次元视觉**：高透毛玻璃拟态（Glassmorphism）、微渐变光晕背景、支持明暗主题切换。
- **SEO 深度优化**：支持 TDK 配置、社交分享卡片（Open Graph & Twitter Card）与软件结构化微数据。
- **防失联与备用线路**：内置一键复制主线、备用线路与社群入口。
- **原生广告/赞助位预留**：提供原生卡片广告位、顶部通告栏及底部赞助商位，均支持独立一键开关。

---

## 本地开发与打包

```bash
# 1. 安装项目依赖
npm install

# 2. 启动本地开发热重载服务 (访问 http://127.0.0.1:4321)
npm run dev

# 3. 本地打包静态产物 (输出到 dist/ 目录)
npm run build

# 4. 本地预览打包产物
npm run preview
```

---

## 业务配置指引 (`src/config/site.ts`)

所有本地默认配置均集中在 `src/config/site.ts` 文件内：

### 1. 修改或增加产品卡片
```typescript
products: [
  {
    id: 'web-portal',
    name: '网页端入口',
    type: 'web',
    badge: 'Web 网页在线端',
    subtext: '无需安装 · 即开即看',
    description: '在线浏览与播放平台...',
    features: ['多源聚合和在线播放', '实时弹幕互动'],
    themeColor: '#00f2fe',
    primaryAction: { label: '立即进入网页端', url: 'https://example.com/' },
    secondaryActions: [
      { label: '备用线路', url: 'https://backup.example.com/' }
    ]
  },
  // 想要新增产品，只需在数组内追加一个对象即可自动生成对应卡片
]
```

### 2. 广告与赞助位开关
```typescript
// 顶部通告栏（设 enabled: false 即可完全隐藏）
topNoticeBanner: {
  enabled: false,
  tag: '赞助推荐',
  text: '活动公告或赞助推荐文案...',
  url: 'https://sponsor.example.com',
  actionLabel: '前往查看'
},

// 原生卡片广告位（设 enabled: false 自动隐藏，产品卡片会自动重排）
cardAds: [
  {
    id: 'ad-slot-1',
    enabled: false,
    title: '赞助商推广标题',
    description: '推广简介文案...',
    tag: '赞助合作 · AD',
    targetUrl: 'https://sponsor.example.com'
  }
]
```

### 3. 模块显隐控制
```typescript
showMockupStage: false,        // 设为 false 隐藏实机预览展台
showFuturePlaceholder: false,  // 设为 false 隐藏“更多生态正在孵化”卡片
```

### 4. 看板娘台词与语音配置 (`src/config/mascot.ts`)
- **双模运作（在线优先 + 本地兜底）**：
  * **在线实时接口**：部署到 Cloudflare Pages 时，会自动启用 `functions/meme/random.ts` 边缘函数，走专用 `/meme/random` 路由。
  * **本地全量兜底**：内置本地语录与静态语音资源（位于 `src/data/sbhzm-fallback.json`），断网或上游超时时自动回退。
  * **点击发声**：点击看板娘随机播放语音，默认音量为 **50%**。
  * **更新本地数据**：可在终端运行 `npm run update:sbhzm` 或 `npm run sync` 同步数据。
- **公共 API 接口 (`GET /meme/random`)**：
  * 支持跨域 CORS (`*`)，返回格式：
    `{ "code": 200, "quote": "语录文本", "voice": { "id": "...", "title": "...", "url": "https://...", "category": "...", "duration": 0 }, "volume": 0.5, "isLive": true }`
- **环境变量覆盖**：
  若在 Cloudflare Pages 设置了 `PUBLIC_MASCOT_QUOTES`，优先展示自定义的专属台词。

---

## ⚡ Cloudflare Pages 环境变量自定义（紧急换源/改名/发通知）

项目支持通过 **Cloudflare Pages 环境变量**直接在后台修改主站域名、备用链接、站点标题、标语及紧急通知，**修改后重新部署即可生效，无需修改本地代码**。

进入 Cloudflare Pages 项目后台 $\rightarrow$ **Settings** $\rightarrow$ **Environment variables** 添加以下变量：

| 变量名称 | 作用说明 | 示例 / 说明 |
| :--- | :--- | :--- |
| **`PUBLIC_MAIN_URL`** | **官方主线域名** | `https://example.com/`（自动同步主线卡片、主按钮与 SEO 链接） |
| **`PUBLIC_BACKUP_URL`** | **官方备用线路** | `https://backup.example.com/`（自动同步备用线路列表与卡片按钮） |
| **`PUBLIC_BACKUP_LINES`** | **全量自定义线路列表** | 支持每行一条 `线路名称\|链接`，或者 JSON 数组（可追加多条线路） |
| **`PUBLIC_APP_DOWNLOAD_URL`** | **客户端下载地址** | `https://download.example.com/releases` |
| **`PUBLIC_SITE_TITLE`** | **网站页面标题** | `站点名称 - 官方发布页与线路导航` |
| **`PUBLIC_SITE_DESCRIPTION`** | **网站 SEO 描述** | 自定义搜索引擎展示简介 |
| **`PUBLIC_BRAND_NAME`** | **品牌名称** | `站点品牌名` |
| **`PUBLIC_BRAND_SLOGAN`** | **Hero 首页标语** | `连接你的 二次元世界` |
| **`PUBLIC_BRAND_DESCRIPTION`** | **Hero 介绍文案** | 首页核心介绍文案 |
| **`PUBLIC_PILL_TEXT`** | **首页徽章文字** | `官方认证` 或 `最新可用线路` |
| **`PUBLIC_TOP_NOTICE`** | **顶部紧急通知横幅** | 填入文字后**顶部通知栏会自动显示**，留空则隐藏 |
| **`PUBLIC_TOP_NOTICE_URL`** | **顶部通知跳转链接** | 点击通知后跳转的地址 |
| **`PUBLIC_TELEGRAM_URL`** | **Telegram 社群链接** | `https://t.me/your_channel` |
| **`PUBLIC_MASCOT_QUOTES`** | **看板娘台词** | 每行一句，或使用分号 / 竖线分隔 |

> 💡 **小贴士**：
> 需要切换域名时，只需在 Cloudflare Pages 的 **Environment variables** 中更新 `PUBLIC_MAIN_URL` 或 `PUBLIC_BACKUP_URL`，然后在 **Deployments** 页面点击 **Retry deployment**，整站链接即会同步更新。

---

## 零成本部署到 Cloudflare Pages

### 方案 A：直接打包上传（无需授权 GitHub）

如果不想给 Cloudflare 授权 GitHub 仓库权限，可以直接上传本地打包好的 `dist/` 目录：

#### 步骤 1：本地执行打包
```bash
npm run build
```
打包完成后会在项目根目录下生成 `dist/` 文件夹。

#### 步骤 2：网页端拖拽上传
1. 打开并登录 [Cloudflare 控制台](https://dash.cloudflare.com/)。
2. 左侧点击 **Workers 和 Pages (Workers & Pages)**。
3. 点击 **创建应用程序 (Create application)**。
4. 选择 **Pages** 标签，点击右侧的 **直接上传 (Upload assets)**（不要点“连接到 Git”）。
5. 输入项目名称（如 `anime-hub-portal`），点击 **创建项目**。
6. 将本地生成的 **`dist` 文件夹拖拽入上传区域**。
7. 点击 **部署站点 (Deploy site)**，完成后会自动分配一个 `*.pages.dev` 域名。

#### 步骤 3（可选）：使用 Wrangler 命令行一键部署
后续更新也可以在终端通过 Cloudflare 官方 CLI 工具直接部署：
```bash
# 打包并推送到 Cloudflare Pages
npm run build
npx wrangler pages deploy dist --project-name anime-hub-portal
```

---

### 方案 B：关联 GitHub 仓库自动部署（推送自动更新）

如果希望每次 `git push` 后由 Cloudflare 自动完成编译与发布：
1. 打开 [Cloudflare 控制台](https://dash.cloudflare.com/) → **Workers 和 Pages** → **创建应用程序** → **Pages** → **连接到 Git**。
2. 授权并选择你的代码仓库。
3. 配置构建参数：
   - **Framework preset (框架预设)**：选择 **`Astro`**
   - **Build command (构建命令)**：`npm run build`
   - **Build output directory (输出目录)**：`dist`
   - **Environment variables (环境变量)**：添加 `NODE_VERSION` = `20`
4. 点击 **保存并部署** 即可。

---

## 自定义域名绑定

无论采用哪种部署方案，都可以在 Cloudflare Pages 项目后台中进入 **自定义域 (Custom domains)** → **设置自定义域**，填入自己的域名（例如 `example.com` 或 `hub.example.com`），Cloudflare 会自动完成 DNS 解析配置并签发免费 SSL 证书。
