---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云 安装 hugo 静态博客'
slug: onecloud-install-hugo
tags: ['玩客云', 'Hugo', '静态博客', 'OneCloud']
categories: ['玩客云']
---

## 先来老一套

### 更改时区

```bash
tzselect
cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

### 更换国内源

```bash
sed -i.bak 's/deb.debian.org/mirrors.ustc.edu.cn/g' /etc/apt/sources.list

sed -i.bak 's#http://apt.armbian.com#https://mirrors.ustc.edu.cn/armbian#g' /etc/apt/sources.list.d/armbian.list
# sed -i.bak 's#http://apt.armbian.com#https://mirrors.tuna.tsinghua.edu.cn/armbian#g' /etc/apt/sources.list.d/armbian.list

apt update
apt list --upgradable
apt upgrade -y

apt autoremove
```

### 安装需要的软件

```bash
apt install git zsh wget curl vim screen neofetch -y
```

### 使用国内源安装 ohmyzsh

```bash
sh -c "$(curl -fsSL https://gitee.com/Devkings/oh_my_zsh_install/raw/master/install.sh)"
```

### 下载hugo

官方github repo的二进制包安装的方法

```bash
mkdir -p /opt/hugo
cd /opt/hugo
wget https://github.com/gohugoio/hugo/releases/download/v0.121.0/hugo_0.121.0_linux-arm.tar.gz
tar -zxvf hugo_0.121.0_linux-arm.tar.gz
```

### 配置环境变量

```bash
vim ~/.zshrc
```

添加以下内容：

```
export PATH=$PATH:/opt/hugo
```

```bash
source ~/.zshrc
```

```bash
hugo -h
```

看是否正常输出

### 下载主题

```bash
git submodule add https://kkgithub.com/hugo-paper themes/paper
git clone https://kkgithub.com/vaga/hugo-theme-m10c.git themes/m10c
```