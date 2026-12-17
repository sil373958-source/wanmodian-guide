# 万魔殿攻略站 —《酒鬼女神的酒诡》攻略站 MVP

一个可以直接部署的静态攻略站：纯 HTML + CSS + JS，没有构建步骤，没有依赖。
今天的目标：30 分钟内让它上线，拿到一个能访问的网址。

## 目录结构

```
wanmodian-guide/
├── index.html            首页（今日酒单）
├── guides/
│   ├── beginner.html     新手入门
│   ├── endings.html      全结局解锁（11 个结局）
│   ├── keys.html         三把钥匙获取方法
│   ├── cards.html        卡牌系统
│   ├── achievements.html 成就攻略
│   └── faq.html          常见问题（带 FAQ 结构化数据）
├── privacy.html          隐私政策（AdSense 审核要用）
├── 404.html              404 页
├── assets/
│   ├── style.css         全站样式
│   ├── main.js           导航 / 阅读进度 / 目录高亮
│   └── favicon.svg
├── robots.txt
├── sitemap.xml
└── ads.txt               AdSense 通过后填
```

## 上线三步（约 30 分钟）

### 1. 代码放到 GitHub

- 注册 / 登录 github.com → New repository → 名称填 `wanmodian-guide` → 选 Public → Create
- 网页端：点 "uploading an existing file"，把 `wanmodian-guide` 文件夹里的**全部内容**拖进去（注意 `guides` 和 `assets` 两个文件夹要一起拖，保持目录结构），Commit。
- 或者命令行：

```bash
cd wanmodian-guide
git init
git add .
git commit -m "first version"
git branch -M main
git remote add origin https://github.com/<你的用户名>/wanmodian-guide.git
git push -u origin main
```

### 2. 部署到 Cloudflare Pages（免费，国内访问一般比 Vercel 稳）

1. 登录 dash.cloudflare.com → Workers & Pages → Create → Pages → Connect to Git → 选 `wanmodian-guide`
2. 构建设置：Framework preset = None，Build command 留空，Build output directory 填 `/`
3. Save and Deploy → 得到 `https://wanmodian-guide.pages.dev`

备选：Vercel（vercel.com → Add New → Project → 选仓库 → Deploy），同样不需要构建命令。

### 3. 买域名并绑定

1. Cloudflare Registrar / Porkbun / Namecheap 买一个域名（.com 约 $10/年，.xyz 首年更便宜）
2. Cloudflare Pages → 你的项目 → Custom domains → Set up a custom domain → 输入域名
3. 域名如果也托管在 Cloudflare，DNS 一键加好；否则按提示去域名商处加 CNAME
4. SSL/TLS 设为 Full，打开 Always Use HTTPS

## 部署前必须改的 4 处

1. **域名**：把全站的 `https://example.com` 换成你的域名——`index.html`、`guides/*.html`、`privacy.html` 里的 `canonical` / `og:url`，以及 `sitemap.xml`、`robots.txt`（可以用编辑器的“全部替换”）。
2. **邮箱**：`privacy.html` 里的 `hi@example.com` 换成你自己的。
3. **内容核实与补全**（这是你接下来一周的活）：
   - 11 个结局目前只写了能确认的 4 个，其余 7 个待补；
   - 「心生地狱」成就、检查 / 双拳两张卡的效果还是空的；
   - 每补一条，页面就更像“这个站的”，而不是到处都有的搬运。
4. **提交搜索引擎**：域名生效后，去 Google Search Console 和 Bing Webmaster Tools 添加站点 → 提交 `sitemap.xml`。

## 广告接入（AdSense）

- 申请：google.com/adsense → 添加你的域名 → 按提示在 `<head>` 里放验证代码
- 审核看四件事：站点已上线、有若干篇原创内容页、有隐私政策页、能联系到你
- 通过后：把广告代码放到 `</head>` 前；把 AdSense 后台「网站 → ads.txt」给你的那一行填进 `ads.txt`
- 广告位置先只放 1–2 处（正文上方一个、文末一个），弹窗和自动广告全关——攻略站靠回头客，别把人赶跑

## 怎么把这个站复制成下一个游戏

1. 复制整个 `wanmodian-guide` 文件夹，改名为新游戏
2. 全站替换游戏名、标题、描述、正文（让 AI 按现有 HTML 结构重写）
3. `sitemap.xml` 和 `robots.txt` 换新域名
4. 部署为新项目

## 本地预览

```bash
cd wanmodian-guide
python3 -m http.server 8080
# 浏览器打开 http://localhost:8080
```

（直接双击 `index.html` 也能看，但用本地服务器更接近线上效果。）
