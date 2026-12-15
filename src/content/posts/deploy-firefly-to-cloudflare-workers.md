---
title: 把 Firefly 博客部署到 Cloudflare Workers
published: 2026-12-15
draft: false
description: 从 fork 仓库到绑定自己的域名，把这套 Astro 博客搬到 Cloudflare Workers，连上 Git 后推代码就自动更新。
tags: [Cloudflare, Astro, 部署, Workers]
---

Firefly 是一套纯静态的 Astro 博客。Cloudflare 上能跑它的地方有两个，Workers 和 Pages。这个仓库自带 `wrangler.jsonc`，走 Workers 最省事：部署完直接拿到一个 `workers.dev` 地址，想换自己的域名也就是在面板里点几下。这篇从头走一遍，最后连上 Git，做到推代码就自动更新。

先把几个词说清楚。Workers 是 Cloudflare 的边缘运行环境，静态文件可以作为「静态资源」挂在它下面，你不用自己写 Worker 代码。Pages 是另一条做静态站的产品线，配置和 Workers Builds 不通用，别混着看。这个项目构建完的东西全在 `dist`，部署做的事就是把 `dist` 传上去。

## 动手前准备

- 一个 Cloudflare 账号，免费版够用
- 把主题 fork 到你自己的 GitHub，也就是 `你的用户名/Firefly`
- Node.js 22.23.4 或更高，pnpm 12。版本不够构建会半路失败
- 一个想绑的域名，可选。先用 `workers.dev` 跑通再绑也不迟

## 第一步：把站点信息改成你的

克隆你 fork 的仓库，装依赖：

```bash
git clone https://github.com/你的用户名/Firefly.git
cd Firefly
pnpm install
```

然后改 `src/config/siteConfig.ts`。这里有个坑必须提醒：`site_url` 不能留空。Astro 的 sitemap 和 RSS 都要拿它生成绝对地址，空着直接构建失败。还没想好域名就先填 `https://example.com` 占位，等拿到 `workers.dev` 地址再回来换。

同一个文件里还有个 `pages` 配置，控制哪些页面开关。用不到的页面（比如 B站追番、番组计划）关掉，能少拉一堆数据。

作者信息在 `src/config/profileConfig.ts`，昵称、签名、头像、GitHub 链接都在这里。头像替换 `src/assets/images/avatar.avif` 就行。

## 第二步：本地先跑通构建

部署之前，先在本机确认构建没问题：

```bash
pnpm build
```

这一步会依次生成 GitHub 卡片数据、LQIP 占位图，跑 Astro 构建，再做字体子集和 Pagefind 搜索索引。全部跑完、`dist` 里有 `index.html`，才算准备好。本地都过不了，推到云端只会更麻烦。

这一步耗时不短，第一次跑几分钟很正常。

## 第三步：部署，拿到 workers.dev 地址

在项目根目录装好 Wrangler（项目已经把它列进依赖，`node_modules` 里有），直接执行：

```bash
npx wrangler deploy
```

第一次会用浏览器让你登录 Cloudflare 账号，授权后它会读项目里的 `wrangler.jsonc`：

```jsonc
{
  "name": "firefly-blog",
  "compatibility_date": "2026-12-14",
  "compatibility_flags": ["nodejs_compat"],
  "assets": {
    "directory": "./dist"
  }
}
```

`assets.directory` 指向 `./dist`，告诉 Wrangler 把构建好的静态文件放这里。`name` 是 Worker 的名字，会变成 `firefly-blog.你的账号.workers.dev` 这样的地址，你可以改成自己喜欢的。

部署成功后终端会打印一个 `workers.dev` 地址，打开看看，页面正常就说明通了。

**记得回头把 `site_url` 改成这个真实地址**，然后重新构建、部署一次。不然 sitemap 和 RSS 里写的还是占位域名。

## 第四步：连上 Git，实现推代码自动更新

手动部署适合验证，长期用还是让 Cloudflare 盯着仓库，推一次代码自动构建并部署一次。这个功能叫 Workers Builds。

打开 Cloudflare 面板，进 **Workers & Pages**，选中刚建好的 Worker，然后：

1. 进入 **Settings → Build**，找到 Git 连接，选你 fork 的那个 GitHub 仓库。
2. 填构建设置，这几项最关键：

| 设置项 | 填什么 | 为什么 |
|--------|--------|--------|
| Build command | `pnpm build` | 项目自定义了构建脚本，不是普通的 `astro build` |
| Deploy command | `npx wrangler deploy` | 默认值就是这个 |
| Root directory | `./` | 仓库根目录就是项目根目录 |
| Production branch | `main` | 你希望哪个分支的推送触发上线 |

3. 保存。之后往这个分支推代码，Cloudflare 会先跑构建、再跑部署，两步都过才上线。

这里有两个特别容易踩的坑。

**一是分支名。** Production branch 必须和你实际推送的分支一致。如果面板里写的是 `main`，你却一直在 `master` 上提交，构建永远不会触发，而且没有任何报错。改分支名的时候，GitHub 仓库的默认分支和这个设置要一起改。

**二是构建命令别填错。** 这个项目的 `pnpm build` 不只是一句 `astro build`，后面还跟着字体子集和搜索索引的生成。填成 `npx astro build` 也能出页面，但 Pagefind 搜索和部分优化会缺失。另外别在 `wrangler.jsonc` 里再配一遍 `build.command`，Workers Builds 的构建命令和 Wrangler 的自定义构建是两套东西，都配上会构建两次。

Node 版本也要留意。项目要求 22.23.4 以上，Workers Builds 默认版本如果偏低，在 **Build variables and secrets** 里加一条 `NODE_VERSION` 指到 22。

## 第五步：绑自己的域名

用 `workers.dev` 地址用着没问题，但想挂自己的域名（比如 `blog.example.com`）有两种方式。

**方式一，改配置文件。** 在 `wrangler.jsonc` 里加 `routes`：

```jsonc
"routes": [
  {
    "pattern": "blog.example.com",
    "custom_domain": true
  }
]
```

改完重新部署一次才生效。前提是 `example.com` 这个域已经作为 zone 加进你的 Cloudflare 账号，并且同名主机上没有别的 CNAME 记录。Cloudflare 会自动建 DNS 记录并签发证书，不用你手动配。

**方式二，在面板里点。** 进入 Worker 的 **Settings → Domains & Routes → Add → Custom Domain**，输入域名，确认。效果一样。

根域和 `www` 是两个不同的域名，都要服务就得分别加。加完去 `siteConfig.ts` 把 `site_url` 换成你最终用的那个域名，再推一次代码。

## 收个尾

整套流程走下来就五步：改配置、本地构建、首次部署、连 Git、绑域名。之后的日常只剩一件事，写文章，推代码。

排查问题时按这个顺序看：页面没更新先看 Workers Builds 最近一次构建是不是成功、分支对不对；搜索用不了看构建命令是不是完整的 `pnpm build`；RSS 和 sitemap 地址不对看 `site_url` 填对没有。大部分问题都落在和这三个地方。
