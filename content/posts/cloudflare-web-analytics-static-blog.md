---
date: '2026-12-17T09:08:06+08:00'
draft: false
title: '给静态博客加上访客统计：Cloudflare Web Analytics 接入记'
slug: cloudflare-web-analytics-static-blog
tags: ['Hugo', 'Cloudflare', 'Web Analytics', '访客统计', 'GitHub Pages']
categories: ['博客']
---

静态博客没有后端，装不了统计插件。这篇记录我给博客接上访客统计的全过程——为什么选 Cloudflare Web Analytics、灰云橙云的区别、怎么拿到 token、脚本往哪放，以及中途踩的一个 git 坑。文中的 token、域名、内网地址均已用占位符替换。

## 为什么选 Cloudflare Web Analytics

博客是纯静态的（Hugo 生成，GitHub Pages 托管），可选的方案大概三类：

| 方案 | 费用 | 隐私 | 国内加载 | 结论 |
|---|---|---|---|---|
| Cloudflare Web Analytics | 免费、无浏览量上限 | 无 Cookie、无指纹 | 脚本很轻 | ✅ 最合适 |
| Google Analytics | 免费 | 有 Cookie、需隐私弹窗 | 经常加载失败 | 放弃 |
| Umami 自托管 | 免费 | 数据自主 | 取决于服务器 | 要额外维护 |

我域名本来就在 Cloudflare，Web Analytics 又是免费的、不采集 Cookie，还能看到热门页面、来源、地域分布——没有理由不选它。

一个前提要先讲清楚：**它的统计靠页面里一段 JS 信标（beacon）**，不是服务器日志分析。所以装了广告拦截器的访客会漏统计，这是所有 JS 统计的通病。

## 绕不开的一课：灰云和橙云

接入时卡了半天，根源就是没搞清楚这两个概念。

Cloudflare 里每个域名记录有两种状态：

- **灰云（DNS only）**：Cloudflare 只做域名解析，把域名翻译成 IP，访客直接连你的源站。流量不过 Cloudflare。
- **橙云（Proxied）**：访客先连 Cloudflare，再由它转发到源站。流量经过 Cloudflare，隐藏真实 IP、有 CDN 加速，还能自动修改页面内容。

关键点来了：

> **Web Analytics 的"自动注入"只对橙云有效**——因为只有流量经过 Cloudflare，它才能在返回的 HTML 里塞进统计脚本。

但我的站托管在 GitHub Pages 上，**必须用灰云**。因为 GitHub Pages 自己会签证书，套上橙云后 Cloudflare 也要签，两边互相重定向，网站直接打不开（循环重定向）。所以当初配 DNS 时特意选了灰云，这是正确且必要的。

两个需求就冲突了：GitHub Pages 要灰云，自动统计要橙云。解决办法只有一个——**走手动模式，自己把脚本放进网页**。Cloudflare 对非代理站点是支持的（上限 10 个），只是不给自动注入而已。

## 拿 token 的正确姿势

在 Cloudflare 后台走"添加站点"的向导时，如果它检测到你的域名在账号下，会默认走"自动安装"——对灰云无效，而且**这时候页面上看不到 token**。

token 藏在 **Manage site** 里：

1. 打开 Web Analytics 页面，找到你添加的站点
2. 点那一行的 `⋯` → **Manage site**
3. 会看到三个选项：
   - Enable（自动注入，灰云下无效）
   - **Enable with JS Snippet installation**（手动装 JS 代码）← 选这个
   - Disable
4. 点 **Update** 保存，页面就会显示一段带 token 的代码：

```html
<!-- Cloudflare Web Analytics -->
<script type='module' src='https://static.cloudflareinsights.com/beacon.min.js'
  data-cf-beacon='{"token": "<你的token>"}'></script>
<!-- End Cloudflare Web Analytics -->
```

那个 32 位的 `<你的token>` 就是关键。顺带一提，切换这个选项**只影响脚本加载方式，不会动你的 DNS、不会把灰云变橙云**，放心改。

## 脚本往哪放：layout 覆盖的坑

拿到代码后，要把它插进 Hugo 生成的所有页面。最直接的想法是改主题的 `baseof.html`，把脚本加到 `</body>` 前——但这里有个坑：

> 主题是 **git submodule**，直接改主题文件，主仓库跟踪不到，以后更新主题就没了。

正确做法是用 **Hugo 的布局覆盖机制**：在主仓库根目录建 `layouts/_default/baseof.html`，内容照抄主题的模板，在 `</body>` 前加上那段脚本。Hugo 构建时会优先用主仓库的这份，submodule 怎么更新都不影响。

然后照常生成静态页，验证脚本确实注入了：

```bash
hugo -b "<你的baseURL>" --cleanDestinationDir
grep -rl 'cloudflareinsights.com/beacon.min.js' public --include='*.html' | wc -l
```

文章首页、文章页都会带上脚本。分类页、标签页和跳转页有没有无所谓——访客真正会停留的是正文。

## 中途踩的 git 坑

推送时遇到一个有意思的问题：一键发布脚本明明打印了"推送成功"，但公网死活不更新。

查下来发现，脚本里写的是 `git push | tail -3`——管道会吞掉 push 的退出码，所以**推送被拒绝了，脚本却误报成功**。

真正的原因是分叉：我之前在 GitHub 网页上手动创建过一个 `CNAME` 文件，产生了一个本地没有的提交，导致本地 push 是非快进的，被服务端拒绝。

处理方法：

```bash
git fetch github main
git rebase github/main   # 把远端多出来的提交并进来
git push github main
```

内网仓库如果也被 rebase 改写了历史，用 `--force-with-lease` 对齐——它会确认远端没被别人动过才覆盖，比直接 `-f` 安全：

```bash
git push --force-with-lease origin main
```

最后确认本地、内网、GitHub 三方 HEAD 一致，工作区干净。GitHub Actions 重新构建后，用 curl 抓一下真实页面，看到 token 就说明彻底生效了。

## 怎么查看数据

记一个地址就够了：

```
https://dash.cloudflare.com/?to=/:account/web-analytics
```

登录后点你的站点卡片，能看到：

- **Page views**（浏览量）、**Visits**（访客会话）
- 热门页面、流量来源、国家/地区、设备分布
- 顶部可切换时间范围
- 附带 Core Web Vitals（LCP、CLS 等），能看出页面加载快不快

数据**不是实时的**，有延迟，通常几分钟到几小时才汇总。想验证是否生效，用无痕窗口访问几次自己的博客，过几分钟再回来看数字有没有涨。

它是无 Cookie 统计，看不到"具体是谁"，只有汇总数字——这既是隐私友好的体现，也是免费的原因。

## 小结

整个流程走下来，核心就三点：

1. 静态站加统计靠 JS 信标，Cloudflare Web Analytics 免费又干净，是这类站点的优选
2. GitHub Pages 必须灰云，所以统计要走手动 beacon 模式，token 在 Manage site 里切
3. 脚本放进主仓库的 `layouts/_default/baseof.html`，绕开 submodule 的坑

唯一要留意的坑是发布脚本——如果你也写了 `git push | tail` 这种管道，记得检查退出码，别让"成功"的假象骗了你。
