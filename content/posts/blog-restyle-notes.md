---
title: "今天给我的博客折腾了下换肤，顺手踩了几个坑"
date: 2026-12-17
categories: ["博客", "Hugo"]
tags: ["Hugo", "m10c", "前端样式", "踩坑记录"]
draft: false
---

# 今天给我的博客折腾了下换肤，顺手踩了几个坑

本来就是想改点小地方，结果一上午就这么过去了😂

说来就三件事：表格没线、颜色太暗、头像糊得没法看。听着都是小事对吧，但真上手了才发现，每件背后都藏着点"哦原来是这么回事"的东西，不记一下回头肯定忘。

## 表格：一根线都没有，我还以为我 markdown 写废了

先说表格。我在文章里丢了个对比表格，打开一看——就一堆字挤一块儿，连根线都没有。

我当时还挺懵，心想我 markdown 写错了？翻来覆去瞅了半天，语法没毛病啊，生成的 HTML 里 `<table>` 也明明在。

后来一查，嗨，主题的锅。

我用的是 `hugo-theme-m10c`。把它的 CSS 翻了个底朝天，发现这主题压根就没管过 `table / th / td`——一行样式都没写。浏览器默认那点边框在深色底上基本隐形，再被主题样式这么一掺和，就成了我看到的那一坨。

### 那就自己加呗，但主题别乱动

主题是 submodule，直接改源码？想都别想，哪天主题一更新我改的全没了。

好在仓库里本来就有个 `baseof.html` 的覆盖文件，Hugo 优先用这个。我就往它的 `<head>` 里塞了段这个：

```css
.app-container table {
  border-collapse: collapse;
  width: 100%;
  margin: 1.2em 0;
  font-size: .95em;
}
.app-container th,
.app-container td {
  border: 1px solid rgba(74, 67, 54, .28);
  padding: 8px 12px;
  text-align: left;
  vertical-align: top;
}
.app-container th {
  background: rgba(74, 67, 54, .09);
  color: #2f2a22;
  font-weight: 600;
  white-space: nowrap;
}
.app-container tr:nth-child(even) td {
  background: rgba(74, 67, 54, .035);
}
```

几个小心思顺带说下：

- 边框我用的是半透明 `rgba`，没写死颜色。深底浅底都能看——先记着这点，等会儿换配色的时候它直接救了我。
- 表头给点浅底，隔行整个斑马纹，看着不那么闷。
- 选择器前面挂 `.app-container`，只管正文，别把侧栏也带跑了。

## 配色：太暗了，实在受不了

原来那套是深绿黑底 `#253031` + 黄绿字 `#96a879` + 绿主色。我盯了一阵，真的有点压抑。

换的时候我差点翻车——以为改个背景色就完事了。后来才发现 m10c 是按"深色主题"设计的：背景读 `darkColor`、正文读 `lightColor`，这几个变量是一串联动的。想换浅色，不能动一个，得整个一起换。

最后挑了套「奶油纸」，暖米底配琥珀棕，写进 `hugo.toml`：

```toml
[params.style]
  darkestColor  = "#f3ede1"   # 侧栏 / 引用块：暖米色
  darkColor     = "#fffdf7"   # 正文背景：奶油白
  lightColor    = "#4a4336"   # 正文字色：深棕灰
  lightestColor = "#2f2a22"   # 标题色：深棕
  primaryColor  = "#b45309"   # 主色：琥珀棕
```

这时候前面那个随手写的半透明边框就派上用场了：换成浅底以后它照样清清楚楚，一行都不用动。有时候偷懒也是有回报的哈😂

## 头像：「醉」字又糊又扎眼，两个毛病一起治

头像是白字红底的宋体「醉」字。凑近看糊成一团，而且那正红 `#e74c3c` 搁在奶油纸的暖色调里，真的像走错片场，怎么看怎么别扭。

行，一起收拾：

1. **糊**：原图才 **60×60**，可主题 CSS 画的是 `width: 15rem`（240px），硬放大 4 倍，Retina 上更是 8 倍——不糊才见鬼了。我用系统自带的宋体重新画了张 **480×480** 的，正好显示尺寸的两倍，这下字就利索了。
2. **扎眼**：底色从正红换成琥珀棕 `#b45309`，跟主题主色、头像边框一个色系，一下就顺眼多了。

用 Pillow 重画，其实没几行：

```python
from PIL import Image, ImageDraw, ImageFont

f = ImageFont.truetype('Songti.ttc', 240, index=0)   # 系统自带宋体
im = Image.new('RGBA', (480, 480), (180, 83, 9, 255))   # #b45309
d = ImageDraw.Draw(im)
bb = d.textbbox((0, 0), '醉', font=f)
d.text(((480 - (bb[2]-bb[0]))//2 - bb[0],
        (480 - (bb[3]-bb[1]))//2 - bb[1]), '醉', font=f, fill=(255,255,255,255))
im.save('avatar.png', 'PNG', optimize=True)
```

## 中间有个坑，差点把我带沟里

改完配色想本地先看一眼。直接双击 `index.html`——好家伙，页面一点样式没有：链接是浏览器默认那种蓝，头像 logo 撑满整个屏幕。

我当时还怀疑人生，难道白改了？

后来才反应过来：**Hugo 生成的 CSS 是绝对路径**（`/css/main.min.xxx.css` 这种）。用 `file://` 打开的时候，这路径指向系统根目录，CSS 当然加载不到。

在那个目录起个本地服务器走 HTTP 就好了：

```bash
python3 -m http.server 8899 --bind 127.0.0.1
```

然后打开 `http://127.0.0.1:8899/`，才是真的样子。记住了哈：以后本地看静态站，别再傻乎乎双击 HTML。

## 收尾，发上去

这博客的发布路子是把生成目录提交进 git，GitHub Actions 直接发 Pages。所以每次改完都得重新生成，再把产物一起提上去：

```bash
hugo -b "https://blog.sydrz.com/" --cleanDestinationDir
git add -A
git commit -m "..."
git push origin main
```

今天两次提交：

- `b2e45ea`：修表格边框 + 台账塞进 gitignore
- `00fabe5`：奶油纸配色 + 表格边框调深棕 + 高清头像

推上去大概 1 分钟生效。浏览器记得 Cmd+Shift+R 强刷——响应头带 `cache-control: max-age=600`，普通刷新很可能还是缓存里的旧版。

## 随便唠两句

折腾完就这点体会：

- 主题没样式，先找布局覆盖自己补，**别碰 submodule**，不然白干。
- 换配色先看清楚主题是深色还是浅色的，变量经常一串联动，别改一个就以为完事。
- 图片按显示尺寸乘 2 准备（Retina 嘛），60px 的图别硬撑到 240px。
- 本地看静态站用 HTTP 服务器，别双击 HTML。

（今天的实操记录，留个档，下回再折腾少走点弯路。）
