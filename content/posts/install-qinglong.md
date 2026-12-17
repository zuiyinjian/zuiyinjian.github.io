---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '青龙面板安装与配置'
slug: install-qinglong
tags: ["青龙面板", "Docker", "定时任务"]
categories: ["工具软件"]
---

## 安装

### 一键脚本

```bash
wget -q https://raw.githubusercontents.com/yanyuwangluo/VIP/main/Scripts/sh/ql.sh -O ql.sh && bash ql.sh
```

> 缺点：老版本界面

### 拉库

```bash
docker pull whyour/qinglong
```

```bash
docker pull whyour/qinglong:2.10.13 
```

（青龙 2.11.1 后面的版本中某个 BUG 影响到了 32 位 arm，因此如果你是玩客云，推荐旧版本 2.10.13）

> 观察到很多人拉库失败，这边给出两个建议：
>
> 1. 在 config.sh 文件中移除代理
> 2. 手动设置一个能用的代理

### 安装

```bash
docker run -dit -v $PWD/ql:/ql/data -p 5700:5700 --name qinglong --hostname qinglong --restart unless-stopped whyour/qinglong:latest
```

### 初次登录

### 配置依赖

下面提供一些常用依赖，此部分内容感谢：https://blog.csdn.net/Magic_Zsir/article/details/124201351

#### 1. NodeJs 下

```text
ts-md5
@types/node
prettytable
node-telegram-bot-api
tslib
ql
common
fs
typescript
axios
png-js
axios
ws@7.4.3
crypto-js
jieba
global-agent
jsdom -g
moment
form-data
date-fns
node-jsencrypt
require
js-base64
tough-cookie
json5
jsdom
dotenv
qs
```

#### 2. Python3 下

```text
ping3
canvas
requests
jieba
PyExecJS
httpx
```

#### 3. Linux 下

```text
lxml
bizMsg
bizCode
gcc
python-devel
aiohttp
magic
```

### 常用命令

不过一般直接在面板内操作即可：

1. 查看容器名：`docker ps -a`
2. 重启青龙容器：`docker restart 你的容器名`
3. 更新青龙（或者直接面板更新）：`docker exec -it qinglong ql update`
4. 更新青龙并编译：`docker exec -it qinglong ql restart`
5. 拉取自定义仓库，以 Faker 仓库为例：`docker exec -it qinglong ql repo https://ghproxy.com/https://github.com/shufflewzc/faker2.git "jd_|jx_|gua_|jddj_|getJDCookie" "activity|backUp" "^jd[^_]|USER|ZooFaker_Necklace.js|JDJRValidator_Pure|sign_graphics_validate"`
6. 拉取单个脚本，以 Faker 库的资产变更通知为例：`docker exec -it qinglong ql raw https://github.com/shufflewzc/faker2/blob/main/jd_bean_change_new.js`
7. 导出互助码：`docker exec -it qinglong ql code`
8. 通知测试：`docker exec -it qinglong notify test test`
9. 立即执行脚本，以资产变更通知为例：`docker exec -it qinglong task jd_bean_change_new.js now`
10. 并行执行脚本：`docker exec -it qinglong task jd_bean_change_new.js conc`
11. 查看青龙密码，注意你的容器及文件夹名称：`docker exec -it qinglong cat /ql/config/auth.json`
12. 删除 7 天前的所有日志：`docker exec -it qinglong ql rmlog 7`
13. 启动青龙 bot，前提是你已配置好青龙 BOT：`docker exec -it qinglong ql bot`

### 定时规则

```text
*/5 * * * * ?    # 每隔 5 秒执行一次
0 */1 * * * ?    # 每隔 1 分钟执行一次
0 0 2 1 * ? *    # 每月 1 日的凌晨 2 点执行一次
0 15 10 ? *    # MON-FRI 周一到周五每天上午 10:15 执行
0 15 10 ? 6L    # 2002-2006 2002 年至 2006 年的每个月的最后一个星期五上午 10:15 执行
0 0 23 * * ?    # 每天 23 点执行一次
0 0 1 * * ?    # 每天凌晨 1 点执行一次
0 0 1 1 * ?     # 每月 1 日凌晨 1 点执行一次
0 0 23 L * ?    # 每月最后一天 23 点执行一次
0 0 1 ? * L    # 每周星期天凌晨 1 点执行一次
0 26,29,33 * * * ?    # 在 26 分、29 分、33 分执行一次
0 0 0,13,18,21 * * ?    # 每天的 0 点、13 点、18 点、21 点都执行一次
0 0 10,14,16 * * ?    # 每天上午 10 点，下午 2 点，4 点执行一次
0 0/30 9-17 * * ?    # 朝九晚五工作时间内每半小时执行一次
0 0 12 ? * WED    # 每个星期三中午 12 点执行一次
0 0 12 * * ?    # 每天中午 12 点触发
0 15 10 ? * *    # 每天上午 10:15 触发
0 15 10 * * ?    # 每天上午 10:15 触发
0 15 10 * * ? *    # 每天上午 10:15 触发
0 15 10 * * ?    # 2005 2005 年的每天上午 10:15 触发
0 * 14 * * ?    # 每天下午 2 点到 2:59 期间的每 1 分钟触发
0 0/5 14 * * ?    # 每天下午 2 点到 2:55 期间的每 5 分钟触发
0 0/5 14,18 * * ?    # 每天下午 2 点到 2:55 期间和下午 6 点到 6:55 期间的每 5 分钟触发
0 0-5 14 * * ?    # 每天下午 2 点到 2:05 期间的每 1 分钟触发
0 10,44 14 ? 3 WED    # 每年三月的星期三的下午 2:10 和 2:44 触发
0 15 10 ? * MON-FRI    # 周一至周五的上午 10:15 触发
0 15 10 15 * ?    # 每月 15 日上午 10:15 触发
0 15 10 L * ?    # 每月最后一日的上午 10:15 触发
0 15 10 ? * 6L    # 每月的最后一个星期五上午 10:15 触发
0 15 10 ? * 6L    # 2002-2005 2002 年至 2005 年的每月的最后一个星期五上午 10:15 触发
0 15 10 ? * 6#3    # 每月的第三个星期五上午 10:15 触发
```

## 常见玩法

### B站任务脚本

官方教程：https://github.com/RayWangQvQ/BiliBiliToolPro/blob/main/qinglong/README.md

如果遇到下面的错误代码：

```text
-bash: /ql/data/config/extra.sh: no such file or directory
```

原因：这个脚本没有执行权限。

解决方法：

```bash
docker exec -it qinglong bash chmod +x /ql/data/config/extra.sh
docker exec -it qinglong bash /ql/data/config/extra.sh
```

### 京东脚本

https://blog.csdn.net/qq_41847721/article/details/127357865

### 阿里云盘

https://github.com/mrabit/aliyundriveDailyCheck
