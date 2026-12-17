---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云使用1panel安装easyimage'
slug: onecloud-install-easyimage
tags: ['玩客云', '1Panel', 'EasyImage', '图床']
categories: ['玩客云']
---

PDD 上淘了两个玩客云，一个接了打印机在干活，剩一个总不能让它吃灰吧？寻思着给它找点事做——搭个自己的图床得了。下面就是这通折腾的记录，先留个档，下次再弄就不用从头翻。

## 为啥会折腾上这俩玩意儿

先说 1panel，理由其实挺朴素的：

1. 因为我不会装宝塔...
2. 看到 1panel 还有专门为 armv7 做的文档
3. 不想一个一个编译 PHP 环境
4. 我是个懒人，所以索性不折腾，直接上

至于 easyimage，那就更简单了：

1. 想用图库
2. 不想花钱
3. 瞎折腾

## 开始装

### 先把 1panel 装上

一行命令搞定，debian 包直接认到 armv7，这点真挺爽：

```bash
# 这个是debian的 直接认到armv7 真好
curl -sSL https://resource.fit2cloud.com/1panel/package/quick_start.sh -o quick_start.sh && bash quick_start.sh
```

### 再装 easyimage

- 直接去[easyimage官方](https://github.com/icret/EasyImages2.0)下载安装包
- 上传到网站根目录，解压
- 结束

就这么几步，没啥可展开的。

## 中间踩的坑

### 坑在 easyimage 上

大毛病没有，就一个：广场里的缩略图死活不显示。一番百度 + Google 翻下来……

可惜我对 docker 不太懂，人家说的容器那套我是真没看明白。

只好从 php 方向硬啃，一阵 `var_dump();die();` 伺候。

最后定位到是 `glob()` 这个函数的问题。得，结论有了，但原理我还是没整明白——好在下面这段主要配置我看懂了，于是随手给它换了个别的 flags，收工，能跑了😂：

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

踩坑心得：玩客云是 armv7 架构，找包的时候认准 armv7/armhf 的别下错，不然折腾半天都白搭。这种小机器折腾归折腾，真跑起来那一刻还是挺有成就感的。
