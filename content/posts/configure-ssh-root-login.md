---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '配置Debian11服务器允许root用户远程SSH登录'
slug: configure-ssh-root-login
tags: ['玩客云', 'SSH', 'Debian', '远程登录']
categories: ['玩客云']
---

## 安装vim

```bash
apt-get install vim
```

## 利用vim打开并修改 /etc/ssh/sshd_config 文件

将PermitRootLogin设置为yes，PasswordAuthentication设置为yes即可，:wq保存退出。

```bash
vim /etc/ssh/sshd_config

PermitRootLogin yes
PasswordAuthentication yes
```

## 重启ssh服务

```bash
/etc/init.d/ssh restart
```