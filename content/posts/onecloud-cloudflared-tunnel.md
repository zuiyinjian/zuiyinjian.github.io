---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云安装 Cloudflared 隧道（内网穿透）'
slug: onecloud-cloudflared-tunnel
tags: ['玩客云', 'Cloudflared', '隧道', '内网穿透']
categories: ['玩客云']
---

```text
jauderho/cloudflared:latest
```

## 下载与安装

使用国内镜像加速下载：

```bash
curl -L --output cloudflared.deb https://ghfast.top/https://github.com/cloudflare/cloudflared/releases/download/2025.5.0/cloudflared-linux-armhf.deb

sudo dpkg -i cloudflared.deb
```

## 安装并运行服务

使用 Token 安装 Cloudflared 服务：

```bash
sudo cloudflared service install <YOUR_TOKEN>
```

## Docker 方式运行

```bash
docker run -d jauderho/cloudflared:latest tunnel --no-autoupdate run --token <YOUR_TOKEN>
```

## APT 安装（官方源）

```bash
# Add cloudflare gpg key
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null

# Add this repo to your apt repositories
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list

# install cloudflared
sudo apt-get update && sudo apt-get install cloudflared
```

## 常用 Docker 命令

```bash
docker container ls
docker container logs [ID]
docker stop [ID]
```
