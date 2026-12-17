---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云使用1panel安装easyimage'
slug: onecloud-install-easyimage
tags: ['玩客云', '1Panel', 'EasyImage', '图床']
categories: ['玩客云']
---

## 开头说两句

生命在于折腾，作为一个会修电脑的程序员，前段时间在 PDD 收了两个玩客云，一个连着打印机，另一个也不能让它闲着，于是就有了这个实验笔记，留作以后查找使用。

为什么要装 1panel？

1. 因为我不会装宝塔...
2. 看到 1panel 还有专门为 armv7 做的文档
3. 不想一个一个编译 PHP 环境
4. 我是个懒人，所以索性不折腾，直接上

为什么要装 easyimage？

1. 想用图库
2. 不想花钱
3. 瞎折腾

## 安装

### 安装1panel

```bash
# 这个是debian的 直接认到armv7 真好
curl -sSL https://resource.fit2cloud.com/1panel/package/quick_start.sh -o quick_start.sh && bash quick_start.sh
```

### 安装easyimage

- 直接去[easyimage官方](https://github.com/icret/EasyImages2.0)下载安装包
- 上传到网站根目录，解压
- 结束

## 遇到的问题

### easyimage

没有什么大问题，就是广场缩略图不显示，一番百度+Google

可惜我对 docker 不是太懂

只好从 php 方向下手了，一阵 `var_dump();die();`

找到是 glob() 这个函数的问题，那么问题又来了，我还是不懂，就下面的主要部分看懂了，于是乎就随便给了别的 flags，结束完工！！！

```ini
[video]
   # 共享文件夹备注
   comment = blog file folder
   # 文件夹的真实路径
   path = /<挂载点>/video
   # 新建文件的权限
   create mask = 0744
   # 文件夹的权限
   directory mask = 0744
   # 有效的访问用户
   valid users = <用户名>
   # 局域网内是否可见
   browseable = yes
   # 是否可写
   writable = yes
   # 是否只读
   read only = no
   # 是否公开（指是否可以无账号访问）
   public = no
   # 是否访客开放（指是否可以无账号访问）
   guest ok = no
```
