---
date: '2026-12-16T19:06:26+08:00'
draft: false
title: '从写文章到上线只要点一下：我的 Hugo 博客自动化发布流程'
slug: hugo-auto-publish-workflow
tags: ['Hugo', 'Gitea', 'rsync', 'nginx', '自动化部署']
categories: ['博客']
---

很久没用 Hugo 了，最近重新把博客捡起来，顺手把整套「写作 → 提交 → 上线」的流程重做了一遍。目标是：**写完文章不用敲一串命令，点一个按钮就能发布**；同时服务器不装任何构建工具，只负责托管静态文件。

说白了就是想偷懒，但懒也得懒得有章法😂 索性把整套架构和几个关键配置都记下来，有类似需求的朋友可以照着抄。文中的地址、账号、路径均已用占位符替换，请按自己的环境填写。

---

## 一、为什么这么设计

先说说我一开始给自己定的条条框框：

- 写作在一台日常电脑（macOS）上完成；
- 有一台常开的家用服务器，希望它**只托管静态页**，不装 Hugo、不做构建；
- 文章要能版本管理、能回溯；
- 发布动作尽可能简单，最好一键完成；
- 即便忘记手动发布，网站也能最终同步到最新内容。

基于这些约束，最终选了这个组合：

| 环节 | 工具 | 职责 |
|---|---|---|
| 写作端 | Hugo（macOS 本地） | 写 Markdown、生成 `public/` 静态文件 |
| 版本库 | 自建 Gitea | 存放源码 + 生成的 `public/`，作为中转 |
| 服务器 | Git + rsync + cron | 拉取仓库、同步到站点目录 |
| Web | nginx（容器） | 纯静态托管 `public/` |
| 可选前端 | Electron 写作台 | 图形化新建/编辑/发布 |

核心思路一句话：**构建在写作端完成，服务器只做「拉取 + 同步」**。这样服务器保持极简，也避免两端 Hugo 版本不一致导致渲染差异。

```
[写作端 macOS]                [中转]                 [服务器]
 写 Markdown                                          
     │                                                 
  hugo 生成 public/                                    
     │                                                 
  git commit + push ──────────> Gitea 仓库                
                                    │                   
                                    └── git pull ──> rsync ──> nginx ──> 网站
                                                       (cron 每 5 分钟兜底)
```

有个我特意做的取舍：**把生成的 `public/` 也提交进 Git**。这样服务器完全不需要 Hugo，只要会 `git pull` 和 `rsync` 就行；代价是仓库里会有构建产物，但对个人博客来说完全可接受。

---

## 二、写作端：Hugo 本地环境

安装 Hugo（macOS）：

```bash
brew install hugo
```

新建站点后，日常写作只关心 `content/posts/` 目录下的 Markdown 文件。每篇文章开头是 front matter（YAML 或 TOML 均可）：

```markdown
---
title: "文章标题"
date: 2026-12-16
categories: ["随笔"]
tags: ["Hugo"]
---

正文……
```

本地实时预览：

```bash
hugo server -D
```

---

## 三、版本库：自建 Gitea

在服务器上用容器跑一个 Gitea，建一个私有仓库，比如 `my-blog`。写作端生成一对 SSH key 并加到 Gitea 账号里，然后把仓库 clone 到本地：

```bash
git clone ssh://git@<服务器IP>:<SSH端口>/<用户名>/my-blog.git
```

有两个坑我是实打实踩过的：

1. **容器里 Gitea 自带 SSH 服务和宿主 sshd 抢 22 端口**，会导致容器反复重启。解决办法是在 compose 环境里关掉内置 SSH：

   ```yaml
   environment:
     - GITEA__server__START_SSH_SERVER=false
   ```

   然后统一走宿主 sshd 的端口。注意这类配置如果由面板模板托管，改容器内的配置会被覆盖，**要改 compose 文件本身**。

2. Gitea 初始化时如果 Hive/数据库参数不全会装失败，按提示把缺失字段补齐即可。

---

## 四、服务器端：只做同步和托管

### 1. 部署脚本

我在服务器上放了个 `deploy.sh`，就干两件事：拉取最新仓库、把 `public/` 同步到站点目录。

```bash
#!/bin/bash
REPO_DIR="<你的仓库路径>"
SITE_DIR="<nginx 站点目录>"

cd "$REPO_DIR" || exit 1
git pull origin main
rsync -av --delete "$REPO_DIR/public/" "$SITE_DIR/"
```

- `--delete` 保证站点目录和 `public/` 完全一致，删掉的文章也会从站点移除；
- 把脚本设为可执行：`chmod +x deploy.sh`。

### 2. 定时兜底

加一条 crontab，即使忘记手动发布，5 分钟内也会自动同步一次：

```cron
*/5 * * * * /bin/bash <你的仓库路径>/deploy.sh >> <你的仓库路径>/deploy.log 2>&1
```

### 3. nginx 静态托管

用容器跑 nginx，把站点目录挂载为 `/usr/share/nginx/html:ro` 只读挂载。网站地址形如 `http://<服务器IP>:<端口>/`。

服务器这一侧到此为止——没有 Hugo，没有构建，只有 Git、rsync、cron 和 nginx。

---

## 五、一键发布脚本

写作端再放个 `deploy-blog.sh`，把四步串成一步：生成 → 提交 → 推送 → 触发服务器同步。

```bash
#!/bin/bash
set -e

SITE_DIR="<本地博客目录>"
BASE_URL="http://<服务器IP>:<端口>/"
REMOTE_HOST="<用户名>@<服务器IP>"
DEPLOY_SCRIPT="<服务器上的 deploy.sh 路径>"

echo "==> [1/4] 生成静态页"
cd "$SITE_DIR"
hugo -b "$BASE_URL" --cleanDestinationDir 2>&1 | tail -4

echo "==> [2/4] 提交改动"
git add -A
if git diff --cached --quiet; then
    echo "    无改动，跳过提交"
else
    # 提交说明：优先用手动传参，否则自动取本次改动文章的 title
    if [ -n "$1" ]; then
        MSG="$1"
    else
        TITLES=""
        while IFS= read -r f; do
            [ -z "$f" ] && continue
            t=$(grep -m1 -E '^title[[:space:]]*[:=]' "$f" 2>/dev/null \
                | sed -E "s/^title[[:space:]]*[:=][[:space:]]*//; s/^['\"]//; s/['\"]$//" || true)
            [ -z "$t" ] && continue
            if [ -z "$TITLES" ]; then TITLES="$t"; else TITLES="${TITLES}、${t}"; fi
        done < <(git -c core.quotepath=false diff --cached --name-only \
                    --diff-filter=AM -- 'content/' | grep -E '\.md$' || true)
        MSG="${TITLES:-博客更新 $(date '+%Y-%m-%d %H:%M')}"
    fi
    echo "    提交说明: $MSG"
    git commit -m "$MSG" 2>&1 | tail -2
fi

echo "==> [3/4] 推送到版本库"
git push origin main 2>&1 | tail -3

echo "==> [4/4] 触发服务器立即同步"
if ssh -o ConnectTimeout=10 "$REMOTE_HOST" "/bin/bash $DEPLOY_SCRIPT" >/dev/null 2>&1; then
    echo "    已同步"
else
    echo "    立即同步失败，cron 会在 5 分钟内自动补上"
fi

echo ""
echo "发布完成：$BASE_URL"
```

用法：

```bash
~/deploy-blog.sh                  # 自动用改动文章的标题作为提交说明
~/deploy-blog.sh "自定义说明"      # 手动指定提交说明
```

**自动标题**这一行是整个脚本里最实用的小技巧：它从本次暂存的文章里提取 `title` 字段，兼容 `title: "xxx"` 和 `title = "xxx"` 两种写法，还会去掉首尾引号。这样提交历史里每一条都是有意义的文章标题，而不是清一色的 `update`。

第 4 步即时同步失败也不影响最终结果——服务器上的 cron 会兜底。

---

## 六、可选：给流程做个桌面写作台

命令行已经够用，但为了「以后一点就操作」，又用 Electron 包了一个图形界面。功能很直接：

- 左侧文章列表（可搜索），右侧 Markdown 编辑器；
- 顶部按钮：`+ 新建文章`、`保存`、`一键发布`、`打开网站`；
- 底部显示 git 分支、工作区状态和最近提交，发布时显示四步进度和实时日志。

实现上两个关键点：

1. 渲染进程直接读写本地文件和执行脚本，所以用 `nodeIntegration: true` + `contextIsolation: false`，通过 `ipcRenderer` 和主进程通信；
2. macOS 上双击 `.command` 启动时要注意环境变量污染——如果终端里恰好设了 `ELECTRON_RUN_AS_NODE=1`，Electron 会当成普通 Node 跑、不弹窗口，所以启动脚本里要先 `unset ELECTRON_RUN_AS_NODE`。首次运行被系统拦截时，给应用做一次 ad-hoc 签名即可。

这个界面本质上就是把上面那个脚本的四个步骤搬到了按钮上，底层流程完全一样。

---

## 七、日常使用流程

搭好之后，写一篇新文章的实际操作就三步：

1. 在写作台里 `+ 新建文章`，填标题，写完正文，`保存`；
2. 点 `一键发布`（或者直接跑 `~/deploy-blog.sh`）；
3. 点 `打开网站` 看效果。

背后发生的事情：

```
hugo 生成 public/ → git commit（标题自动识别）→ push → 服务器 git pull + rsync → nginx 更新
```

就算什么都不点，服务器的 cron 每 5 分钟也会拉一次，所以网站永远不会落后太久。

---

## 八、小结

这套流程的价值在于**职责分离**：写作端负责产出，Git 负责中转和版本管理，服务器只负责托管。服务器保持极简，发布动作压缩到一次点击，同时兼顾了「手动立即生效」和「定时自动兜底」两条路径。

如果你也有一台常开的机器和一个想好好写博客的念头，这套方案值得试试。所有配置里涉及的地址、账号、路径，都按自己的环境替换即可。

---

*文中出现的 `<服务器IP>`、`<用户名>`、`<端口>` 及各处路径均为占位符，请根据实际环境填写。*
