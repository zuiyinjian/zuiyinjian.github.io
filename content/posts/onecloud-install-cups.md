---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云安装 CUPS 打印服务器'
slug: onecloud-install-cups
tags: ['玩客云', 'CUPS', '打印服务器']
categories: ['玩客云']
---

## 安装打印机驱动

```bash
# 安装兄弟打印机驱动
apt -y install printer-driver-brlaser
# epson 打印机驱动
apt -y install printer-driver-escpr
# 佳能打印机
apt install printer-driver-gutenprint
# 苹果手机 AirPrint 支持
apt -y install avahi-daemon avahi-discover libnss-mdns

systemctl restart avahi-daemon

apt install avahi-utils
service avahi-daemon start
apt-get -y install avahi-daemon avahi-discover libnss-mdns
service avahi-daemon restart
```

## 系统更新

```bash
apt-get update
apt-get upgrade
```

## 安装 CUPS 及相关软件

```bash
apt install ghostscript -y
apt install dc -y
apt install foomatic-db-engine -y
apt install cups -y
```

## 配置 CUPS

编辑 CUPS 的配置文件：

```bash
vim /etc/cups/cupsd.conf
```

首先将 `Listen localhost:631` 改成 `Listen 0.0.0.0:631`。

然后，在以下 4 个配置段中加入 `Allow all`：

```text
# Restrict access to the server...
<Location />
  Order allow,deny
  Allow all
</Location>

# Restrict access to the admin pages...
<Location /admin>
  Order allow,deny
  Allow all
</Location>

# Restrict access to configuration files...
<Location /admin/conf>
  AuthType Default
  Require user @SYSTEM
  Order allow,deny
  Allow all
</Location>

# Restrict access to log files...
<Location /admin/log>
  AuthType Default
  Require user @SYSTEM
  Order allow,deny
  Allow all
</Location>
```

保存后重启 CUPS 进程：

```bash
service cups restart
```

## 改变时区

```bash
tzselect

cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

## 配置镜像源

```bash
# 清华源
sudo sed -i 's/deb.debian.org/mirrors.tuna.tsinghua.edu.cn/g' /etc/apt/sources.list
# 中科大源
sudo sed -i 's/deb.debian.org/mirrors.ustc.edu.cn/g' /etc/apt/sources.list

cp /etc/apt/sources.list /etc/apt/sources.list.bak
vim /etc/apt/sources.list

apt update
apt list --upgradable
apt upgrade
```

## 安装常用工具

```bash
apt install git zsh wget vim
apt install neofetch
```

## 安装 oh-my-zsh

```bash
sh -c "$(curl -fsSL https://gitee.com/Devkings/oh_my_zsh_install/raw/master/install.sh)"
```

## 安装 lrzsz

```bash
apt install lrzsz
# rz 上传文件到服务端
# sz filename 发送文件到客户端
```
