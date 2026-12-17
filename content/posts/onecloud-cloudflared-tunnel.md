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

玩客云没有公网 IP，想在外面访问家里那点服务只能靠内网穿透。Cloudflared 这套隧道我折腾下来算比较省心的，不用自己搭服务器，拿个 Token 就能通。把几种安装方式都记一下，省得到处翻。

## 先把包弄下来装上

GitHub 直连基本别想，走国内镜像快得多（下面这包是 armhf 的，正对玩客云）：

```bash
curl -L --output cloudflared.deb https://ghfast.top/https://github.com/cloudflare/cloudflared/releases/download/2025.5.0/cloudflared-linux-armhf.deb

sudo dpkg -i cloudflared.deb
```

## 用 Token 把它注册成服务

包装好之后，拿 Cloudflare 后台给的 Token 把服务装上，顺手就跑起来了：

```bash
sudo cloudflared service install <YOUR_TOKEN>
```

把 `<YOUR_TOKEN>` 换成你自己的那一串就行。

## 想用 Docker 跑也行

不想在宿主机上装？直接丢给 Docker 也一样，镜像就是开头那个 `jauderho/cloudflared:latest`：

```bash
docker run -d jauderho/cloudflared:latest tunnel --no-autoupdate run --token <YOUR_TOKEN>
```

## 走官方 APT 源安装

还有一种更"正规"的路子——加 Cloudflare 官方源，之后升级也方便：

```bash
# Add cloudflare gpg key
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null

# Add this repo to your apt repositories
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list

# install cloudflared
sudo apt-get update && sudo apt-get install cloudflared
```

## 平时常用的几个 Docker 命令

容器跑起来之后，查状态、看日志、停服务就靠这几条：

```bash
docker container ls
docker container logs [ID]
docker stop [ID]
```

踩坑心得：玩客云是 armhf 架构，deb 包千万别下成 amd64 的，装不上还以为命令写错了。Token 那串也别手抖复制漏字符，不然服务起不来还一头雾水😅
