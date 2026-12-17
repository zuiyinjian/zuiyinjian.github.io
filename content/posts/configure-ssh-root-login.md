---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '配置Debian11服务器允许root用户远程SSH登录'
slug: configure-ssh-root-login
tags: ['玩客云', 'SSH', 'Debian', '远程登录']
categories: ['玩客云']
---

## 安装 Vim

```bash
apt-get install vim
```

## 用 Vim 打开并修改 /etc/ssh/sshd_config 文件

将 `PermitRootLogin` 设置为 `yes`，`PasswordAuthentication` 设置为 `yes` 即可，然后用 `:wq` 保存退出。

```bash
vim /etc/ssh/sshd_config

PermitRootLogin yes
PasswordAuthentication yes
```

## 重启 SSH 服务

```bash
/etc/init.d/ssh restart
```
