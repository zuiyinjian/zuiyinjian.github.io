---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: 'Linux Ubuntu 设置及删除SWAP虚拟内存详细教程'
tags: ['Linux', 'SWAP', '虚拟内存', 'Ubuntu']
categories: ['Linux']
slug: setup-swap-ubuntu
---

有台 Ubuntu 小机器内存就 1G 左右，跑着跑着就吃紧，动不动卡一下。没辙，只能给它加个 SWAP 顶一顶。下面这套流程是我自己一步步摸出来的——先加、再确认、最后不想用了怎么干净删掉，全记在这儿了。

## 给 Ubuntu 加 SWAP，再顺手删掉

### 先把 SWAP 加上

我习惯先敲一下 `free -m`，看看当前 Swap 到底是个什么状态：

```bash
 root@localhost ~ # free -m      // 查看当前Swap设置情况（可以看到当前系统并没有虚拟内存）
               total        used        free      shared  buff/cache   available
 Mem:            981          73         807           0          99         787
 Swap:             0           0           0
 
 root@localhost ~ # mkdir /swap   // 创建Swap文件夹
 
 root@localhost ~ # cd /swap      // 进入Swap文件夹
 
 root@localhost ~/swap # dd if=/dev/zero of=swapfile bs=1M count=2048  // 创建一个2G的内存配置文件
 2048+0 records in
 2048+0 records out
 2147483648 bytes (2.1 GB, 2.0 GiB) copied, 2.13948 s, 1.0 GB/s
 
 root@localhost ~/swap # chmod 0600 swapfile    // 设置为600权限
 
 root@localhost ~/swap # mkswap swapfile        // 将配置文件转换成Swap文件
 Setting up swapspace version 1, size = 2 GiB (2147479552 bytes)
 no label, UUID=<UUID>
 
 root@localhost ~/swap # swapon swapfile       // 激活Swap文件
 
 root@localhost ~/swap # free -m               // 再次查看Swap情况，确定是否设置成功
               total        used        free      shared  buff/cache   available
 Mem:            981          74          67           0         839         761
 Swap:          2047           0        2047
```

注意：这样设置完的虚拟内存**重启之后就没了**。想让它永久生效，得改 `/etc/fstab`，在最后面添上这么一行：

```bash
 // 编辑`/etc/fstab`文件
 vi /etc/fstab
 
 // 在最后添加以下代码
 /swap/swapfile swap swap defaults 0 0
```

### 不想要了怎么删

删之前我还是先 `free -m` 看一眼现在挂了多少，心里有数再动手：

```bash
 root@localhost ~ # free -m             // 查看当前Swap设置情况（当前系统设置有1162MB的虚拟内存）
               total        used        free      shared  buff/cache   available
 Mem:            981         270         240           6         470         564
 Swap:          1162          29        1133
 
 root@localhost ~ # cat /proc/swaps     // 查看Swap挂载位置（当前系统设置在根目录下/swapfile）
 Filename                                Type            Size    Used    Priority
 /swapfile                               file            1190340 29952   -2
 
 root@localhost ~ # swapoff /swapfile   // 停止Swap交换分区（注意分区位置）
 
 root@localhost ~ # rm /swapfile        // 删除Swap分区文件
 
 root@localhost ~ # vi /etc/fstab       // 删除开机启动项目
```

踩坑心得：`/swap/swapfile` 这个路径得和 `fstab` 里写的一致，删的时候也一样——先 `swapoff` 再删文件，顺序反了容易出乱子。2G 的 SWAP 对 1G 内存的小机器来说差不多够用了，别贪多占着磁盘😂
