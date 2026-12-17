---
date: '2026-06-26T15:41:26+08:00'
draft: true
title: '玩客云 安装 hugo 静态博客'
slug: onecloud-install-hugo
tags: ['玩客云', 'Hugo', '静态博客', 'OneCloud']
categories: ['玩客云']
---

玩客云到手以后总想给它找点正经活干，光吃灰太可惜了。我寻思着把这小机器改成一个能生成静态博客的环境——Hugo 本身就轻，arm 上跑着不费劲。下面是完整搭建过程，从时区一路到主题。

## 先来老一套

新机器到手，照例先把基础环境收拾利索，不然后面全是坑。

### 更改时区

先把时区调成上海，不然日志时间对不上，看着别扭：

```bash
tzselect
cp /usr/share/zoneinfo/Asia/Shanghai /etc/localtime
```

### 更换国内源

国外源在玩客云上慢得让人想砸机器，全换成 USTC 的镜像再更新：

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

日常要用的几个小工具，一次性装齐：

```bash
apt install git zsh wget curl vim screen neofetch -y
```

### 使用国内源安装 ohmyzsh

zsh 装好了，ohmyzsh 走 gitee 的源，速度起码正常了：

```bash
sh -c "$(curl -fsSL https://gitee.com/Devkings/oh_my_zsh_install/raw/master/install.sh)"
```

### 下载 Hugo

我走的是官方 GitHub repo 的二进制包这条路，版本是 `v0.121.0`，arm 版正好对上玩客云：

```bash
mkdir -p /opt/hugo
cd /opt/hugo
wget https://github.com/gohugoio/hugo/releases/download/v0.121.0/hugo_0.121.0_linux-arm.tar.gz
tar -zxvf hugo_0.121.0_linux-arm.tar.gz
```

### 配置环境变量

把 Hugo 的路径加进 zsh 配置里。先用 Vim 打开：

```bash
vim ~/.zshrc
```

在文件里加上这一行：

```
export PATH=$PATH:/opt/hugo
```

保存退出后，让配置立刻生效：

```bash
source ~/.zshrc
```

验证一下装没装好：

```bash
hugo -h
```

看是否正常输出，有版本号吐出来就稳了。

### 下载主题

最后把主题拉下来。paper 用 submodule 方式加，m10c 直接 clone：

```bash
git submodule add https://ghfast.top/https://github.com/nanxiaobei/hugo-paper.git themes/paper
git clone https://ghfast.top/https://github.com/vaga/hugo-theme-m10c.git themes/m10c
```

踩坑心得：玩客云是 arm 架构，Hugo 包一定得选 `linux-arm` 的，下成 amd64 根本跑不起来。另外主题一个走 submodule、一个走 clone，别混着来，不然以后更新容易乱套😂
