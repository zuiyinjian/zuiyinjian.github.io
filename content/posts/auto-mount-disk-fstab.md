---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '自动挂载硬盘（/etc/fstab UUID）'
tags: ['Linux', 'fstab', '自动挂载', '磁盘']
categories: ['Linux']
---

每次重启都得手动挂一遍硬盘，烦不烦？我反正是受够了，索性一次性写进 fstab，从此开机自动就位。这篇就把我折腾的过程记一下，顺带把那几个字段到底啥意思说清楚——毕竟填错了系统可能都起不来😂

## 自动挂载分区（/etc/fstab | UUID）

我照着下面这套流程走了一遍，核心其实就两件事：先拿到 UUID（别用 `/dev/sda1` 这种，盘序一变就翻车），再把那一行写对。

```bash
cat /etc/fstab

查看要挂载硬盘的 UUID
lsblk
mkfs.ext4 /dev/sda1
blkid /dev/sda1

dev/sda2: UUID="<UUID>" BLOCK_SIZE="4096" TYPE="apfs" PARTUUID="<UUID>"

/dev/sda1: UUID="<UUID>" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="<PARTUUID>"

vim /etc/fstab

UUID=<UUID> /<挂载点> ext4 defaults 0 0
UUID=<UUID> /<挂载点> ext4 defaults 0 0
UUID=<UUID> /media/<用户名> ext4 defaults 0 0
UUID=<UUID> /media/<用户名> ext4 defaults 0 0

reboot
df -h

https://gnu-linux.readthedocs.io/zh/latest/Chapter02/00_fstab.html
```

写进去之前，先把每一列是干嘛的搞清楚，别照抄一通结果不知道自己写了啥：

| **序号** | **字段**      | **说明**                                                     |
| -------- | ------------- | ------------------------------------------------------------ |
| ①        | <file system> | 要挂载分区的文件系统。此处建议使用UUID，可以使用`blkid`命令查询分区文件系统的UUID。 |
| ②        | <dir>         | 文件系统的挂载位置。您可以自己创建新的挂载位置，例如本文中创建的/test01和/test02。 |
| ③        | <type>        | 要挂载分区的文件系统类型。您可以使用`blkid`命令查询分区的文件系统类型。 |
| ④        | <options>     | 挂载时使用的参数，一般情况下使用defaults参数。如果需要使用多个参数，通过英文逗号（,）分隔，例如`defaults,noatime`。对于<options>参数的更多说明，请参见[fstab说明](https://wiki.debian.org/fstab)。选择不同的挂载参数可以满足您对文件系统的数据安全性以及性能的要求。更多信息，请参见[使用mount命令挂载ext4文件系统](https://help.aliyun.com/zh/ecs/use-cases/to-mount-an-ext4-file-system-using-the-mount-command)。 |
| ⑤        | <dump>        | dump工具是否对这个文件系统进行备份。0：表示忽略。1：表示进行备份。一般情况下不使用dump工具，可以设置为0。 |
| ⑥        | <pass>        | fsck检查文件系统的优先级。0：表示不检查文件系统。1：如果需要检查，根目录（/）对应的文件系统设置为1。2：如果需要检查，非根目录对应的其他文件系统设置为2。一般情况下，可以设置为0。 |

我自己的习惯是：`dump` 和 `pass` 直接给 0，省心；`options` 平常 `defaults` 就够用，要调再往上叠 `noatime` 这类参数。真填错了也别慌，开机进恢复模式把那行改回来就行。

## 第二种方式（我常用的）

除了写 fstab，我还有个更省事的土办法——直接丢进 `rc.local`，开机执行一条 `mount` 完事：

```bash
mkdir /media/<用户名>
vim /etc/rc.local
mount /dev/sda1 /media/<用户名>
```

不过得提醒一句：现在不少发行版默认不启用 `rc.local`，用之前先确认服务状态，不然写了也不执行，别问我怎么知道的😂 所以真要稳妥，我还是更推荐第一种 UUID 挂载。
