---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: 'FTP'
tags: ['Linux', 'FTP', 'Pure-FTPd']
categories: ['Linux']
slug: setup-ftp-pureftpd
---

FTP 这玩意儿看着老古董，真到要传文件的时候还是绕不开。我最近在 1panel 面板里搭 Pure-FTPd，踩了几个小坑，顺手记下来，省得下次再抓瞎😂

## FTP，从装上到能连上

### 1 安装：我用的 Ubuntu/Debian

我这边是 Ubuntu / Debian 环境，RedHat / CentOS 也能照着来，主要是包管理和配置路径有点差别。

**1、先把 Pure-FTPd 装上**

```bash
sudo apt-get install pure-ftpd
```

**2、改默认配置（这步别跳）**

```bash
# 与 centos 不同，这里需要在 /etc/pure-ftpd/conf 文件夹下执行下列命令，增加对应配置文件：

# 创建 /etc/pure-ftpd/conf/PureDB 文件，内容指定路径 /etc/pure-ftpd/pureftpd.pdb
echo '/etc/pure-ftpd/pureftpd.pdb' > /etc/pure-ftpd/conf/PureDB
# 创建 /etc/pure-ftpd/conf/VerboseLog 文件，开启日志
echo yes > /etc/pure-ftpd/conf/VerboseLog 
# 创建 /etc/pure-ftpd/conf/NoAnonymous 文件，拒绝匿名登录
echo yes > /etc/pure-ftpd/conf/NoAnonymous
# 创建 /etc/pure-ftpd/conf/PassivePortRange 文件，开启被动端口范围 (这里需要根据实际需求调整端口范围)
echo '39000 40000' > /etc/pure-ftpd/conf/PassivePortRange
```

**3、建数据库软链**

```bash
ln -s /etc/pure-ftpd/conf/PureDB /etc/pure-ftpd/auth/50puredb
```

**4、启动服务**

```bash
sudo systemctl start pure-ftpd.service
```

**5、看一眼状态，确认没起失败**

```bash
sudo systemctl status pure-ftpd.service
```

### 2 故障排除：连不上就照这个顺序查

- 如果之前已经安装过 Pure-FTPd，可以直接通过界面同步按钮同步到 1panel 上，但是同步过程中无法同步密码，需要在界面上手动编辑；
- 如果无法正常连接，可以从以下方向检查：
  - 防火墙是否开启，是否放行 Pure-FTPd 端口（默认 21，可以通过 netstat -tunlp |grep pure-ftpd 或者 cat /etc/pure-ftpd/pure-ftpd.conf | grep Bind 查询）
  - 是否放行 Pure-FTPd 被动端口（可以通过 cat /etc/pure-ftpd/pure-ftpd.conf | grep PassivePortRange 或者 cat /etc/pure-ftpd/conf/PassivePortRange 文件查询）
  - 是否开启 selinux

有一次 PureDB 配置文件让我改坏了，服务死活起不来，最后就是靠下面这套回滚救回来的——先备份、再新建、再重启：

```bash
sudo mv /etc/pure-ftpd/conf/PureDB /etc/pure-ftpd/conf/PureDB.bak

# 2 创建一个新的配置文件
sudo touch /etc/pure-ftpd/conf/PureDB
# 3 重新启动 pure-ftpd 服务
sudo systemctl restart pure-ftpd.service
# 4 查看服务状态
sudo systemctl status pure-ftpd.service
```

折腾下来我的体会是：Ubuntu 上 Pure-FTPd 的配置全靠 `/etc/pure-ftpd/conf` 目录里有没有那个文件——文件在就生效，不在就走默认。还有被动端口范围一定得跟防火墙对齐，不然能登录却列不出目录，那才叫气人😂
