---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云安装 CUPS 打印服务器'
slug: onecloud-install-cups
tags: ['玩客云', 'CUPS', '打印服务器']
categories: ['玩客云']
---

玩客云这小盒子除了当下载机，还能顺手兼职打印服务器。我把家里的打印机挂上去之后，手机直接 AirPrint 就能打，再也不用开电脑传文件了。整个过程记一下，给想折腾的朋友做个参考😂

## 先把打印机驱动装上

各品牌的驱动一次装齐，省得来回补：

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

## 顺手把系统更到最新

```bash
apt-get update
apt-get upgrade
```

## 正式装 CUPS 和几个搭伙的软件

```bash
apt install ghostscript -y
apt install dc -y
apt install foomatic-db-engine -y
apt install cups -y
```

## 配置 CUPS，让它别只认本机

接下来改 CUPS 的配置文件，我直接用 vim 开怼：

```bash
vim /etc/cups/cupsd.conf
```

第一步，把 `Listen localhost:631` 改成 `Listen 0.0.0.0:631`，不然只能本机访问。

然后在下面这 4 个配置段里各加一行 `Allow all`：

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

改完保存，重启一下 CUPS：

```bash
service cups restart
```

## 时区调成上海

```bash
tzselect

cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

## 换镜像源，下载快一点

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

## 常用工具补齐

```bash
apt install git zsh wget vim
apt install neofetch
```

## 把 oh-my-zsh 装上

```bash
sh -c "$(curl -fsSL https://gitee.com/Devkings/oh_my_zsh_install/raw/master/install.sh)"
```

## 最后装个 lrzsz

```bash
apt install lrzsz
# rz 上传文件到服务端
# sz filename 发送文件到客户端
```

整套下来其实不难，就是 CUPS 那段 `Allow all` 千万别漏——我第一次只改了 `Listen`，结果网页能打开却改不了配置，回头才发现是那几个 `Location` 段没放行。玩客云性能一般，家用打印倒是绰绰有余😂
