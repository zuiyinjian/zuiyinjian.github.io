---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '安装qBittorrent-nox 并设置开机自启'
slug: install-qbittorrent-nox
tags: ["qBittorrent", "BT下载", "Linux", "开机自启"]
categories: ["工具软件"]
---

## 安装 qBittorrent-nox 并设置开机自启

安装 qBittorrent-nox。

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

### 添加开机自启动

```bash
vim  /etc/systemd/system/qbittorrent-nox.service
```

输入以下文本保存：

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

输入以下命令，启动 qbittorrent-nox 并创建服务配置：

```bash
    systemctl start qbittorrent-nox  
```

### 设置开机自动启动 qbittorrent-nox

```bash
    systemctl enable qbittorrent-nox 
```

### 常用命令

启动 Qbittorrent：

```bash
qbittorrent-nox
```

在后台启动 Qbittorrent：

```bash
qbittorrent-nox -d
```

查看 Qbittorrent 版本：

```bash
qbittorrent-nox -v
```

启动 Qbittorrent 并指定 Web 面板的端口：

```bash
qbittorrent-nox --webui-port=xxxx
```

查看帮助：

```bash
qbittorrent-nox -h
```

## 安装 qBittorrent

### 安装软件

运行安装 qb 的命令：

```bash
apt install qbittorrent-nox
```

等待命令执行完即可。

### 创建服务

安装完成后，我们创建 qBittorrent 服务，方便设置开机自启。

执行如下命令：

```bash
vim /etc/systemd/system/qbittorrent.service
```

然后将下面的内容粘贴并保存：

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

执行下面的命令更新服务：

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
