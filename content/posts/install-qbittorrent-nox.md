---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '安装qBittorrent-nox 并设置开机自启'
slug: install-qbittorrent-nox
tags: ["qBittorrent", "BT下载", "Linux", "开机自启"]
categories: ["工具软件"]
---

想在玩客云这类小机器上挂个 BT 下载，无界面的 qBittorrent-nox 是我的首选——占资源少，Web 面板照样能远程管理。这篇把我试过的几种装法、开机自启的配置，还有一堆平时会翻的命令都堆在这儿，省得每次重装都得现查。

## 先把 qBittorrent-nox 装上

直接在机器上装：

```bash
apt update  

apt install qbittorrent-nox
    
wget https://mirror.ghproxy.com/https://github.com/Aniverse/qbittorrent-nox-static/raw/master/install.sh
bash install.sh -u <用户名> -p <密码> -w 8080 -v 4.3.0.lt.1.2.10

bash <(curl -Ls https://mirror.ghproxy.com/https://github.com/Aniverse/qbittorrent-nox-static/raw/master/install.sh) -u <用户名> -p <密码> \
-w 8080 -v 4.3.0.lt.1.2.10

bash <(curl -Ls https://github.com/Aniverse/qbittorrent-nox-static/raw/master/install.sh) -u aaa -p 123456 \
-w 8080 -v 4.2.5.lt.1.2.10

bash <(curl -Ls https://mirror.ghproxy.com/https://github.com/Aniverse/qbittorrent-nox-static/raw/master/install.sh) -u <用户名> -p <密码> \
-w 8080 -v 4.2.3.lt.1.1.14

mkdir -p ~/bin && source ~/.zshrc
wget -qO ~/bin/qbittorrent-nox https://mirror.ghproxy.com/https://github.com/userdocs/qbittorrent-nox-static/releases/latest/download/armv7-qbittorrent-nox
chmod 700 ~/bin/qbittorrent-nox

wget -qO ~/bin/qbittorrent-nox https://mirror.ghproxy.com/https://github.com/userdocs/qbittorrent-nox-static/releases/latest/download/armv7-icu-qbittorrent-nox
```

几种装法我都列着了：有走一键脚本的，有直接 `curl` 管道拉下来跑的，还有手动下 armv7 静态包丢进 `~/bin` 的。版本覆盖 `4.3.0.lt.1.2.10`、`4.2.5.lt.1.2.10`、`4.2.3.lt.1.1.14` 这几个，按自己机器的架构和需求挑，别一股脑全跑。

### 配置开机自启的服务文件

编辑服务文件：

```bash
vim  /etc/systemd/system/qbittorrent-nox.service
```

把下面内容贴进去存好（这里有两套 service 配置，按你实际用的方式二选一）：

```ini
[Unit]
Description=qBittorrent-nox
After=network.target

[Service]
User=root
Type=forking
RemainAfterExit=yes
ExecStart=/usr/bin/qbittorrent-nox -d

[Install]
WantedBy=multi-user.target
      

[Unit]
Description=qBittorrent-nox
After=network.target

[Service]
User=root
Type=exec
Restart=always
RestartSec=5
ExecStart=/root/bin/qbittorrent-nox

[Install]
WantedBy=multi-user.target

```

然后启动服务：

```bash
    systemctl start qbittorrent-nox  
```

### 设为开机自动启动

```bash
    systemctl enable qbittorrent-nox 
```

### 平时常用的几个命令

直接前台启动：

```bash
qbittorrent-nox
```

丢到后台跑：

```bash
qbittorrent-nox -d
```

看版本：

```bash
qbittorrent-nox -v
```

指定 Web 面板端口启动：

```bash
qbittorrent-nox --webui-port=xxxx
```

查看帮助：

```bash
qbittorrent-nox -h
```

## 另一种：安装 qBittorrent

前面是 nox 那套，这里再记一种普通 qBittorrent 的装法，留着备用。

### 装软件

```bash
apt install qbittorrent-nox
```

等它跑完就行。

### 创建服务

装完顺手建个服务，方便设置开机自启：

```bash
vim /etc/systemd/system/qbittorrent.service
```

把这段粘进去保存：

```ini
[Unit]
Description=qBittorrent Daemon Service
After=network.target
[Service]
User=root
ExecStart=/usr/bin/qbittorrent-nox
ExecStop=/usr/bin/killall -w qbittorrent-nox
[Install]
WantedBy=multi-user.target
```

更新一下服务配置：

```bash
systemctl daemon-reload
```

### 常用命令

```text
启动qb
service qbittorrent start

关闭qb
service qbittorrent stop

查看qb状态
service qbittorrent status

开机自启
systemctl enable qbittorrent

关闭开机自启
systemctl disable qbitorrent
```

老实说，这一篇命令攒得有点杂，我基本也没全跑过，都是陆续试的时候顺手记下来的。真要用的话盯住两点就够了：service 文件里 `ExecStart` 的路径要跟你实际装的位置对得上，还有 `daemon-reload` 别忘——改完服务不 reload，怎么起都不生效。
