---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '配置Debian11服务器允许root用户远程SSH登录'
slug: configure-ssh-root-login
tags: ['玩客云', 'SSH', 'Debian', '远程登录']
categories: ['玩客云']
---

玩客云那台 Debian 刚刷好，我用 root 账号 ssh 登进去，结果直接吃了个闭门羹——默认压根不让 root 远程登录。折腾半天发现就差两行配置，顺手记一下，免得下回又抓瞎。

## 先把 Vim 装上

没编辑器改个啥？第一步老老实实装 Vim：

```bash
apt-get install vim
```

## 改 sshd_config，把 root 登录放开

核心就改 `/etc/ssh/sshd_config` 这个文件。先用 Vim 打开它：

```bash
vim /etc/ssh/sshd_config

PermitRootLogin yes
PasswordAuthentication yes
```

进去之后找到这两行，把 `PermitRootLogin` 设成 `yes`，`PasswordAuthentication` 也设成 `yes`。别光改完就跑，记得 `:wq` 保存退出，不然白忙活。

## 重启一下 SSH 才生效

改完配置不会自动生效，得把 SSH 服务重启一下：

```bash
/etc/init.d/ssh restart
```

然后重新拿 root 连一次，能登进去就算成了。

踩坑心得：这俩开关一个管"允不允许 root 登"，一个管"能不能用密码登"，缺哪个都连不上。改之前最好留一个已经登录的会话别断，万一把自己锁门外就尴尬了😂
