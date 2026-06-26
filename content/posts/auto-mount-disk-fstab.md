---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '自动挂载硬盘（/etc/fstab UUID）'
tags: ['Linux', 'fstab', '自动挂载', '磁盘']
categories: ['Linux']
---

## 自动挂载分区（/etc/fstab | UUID）

```bash
cat /etc/fstab

查看 要挂在硬盘的uuid
lsblk
mkfs.ext4 /dev/sda1
blkid /dev/sda1

dev/sda2: UUID="1f42faf6-7c3e-4e67-906d-e2933fc09a47" BLOCK_SIZE="4096" TYPE="apfs" PARTUUID="33192000-f546-488a-8a4b-754a044ef739"

/dev/sda1: UUID="64f2822e-44c1-498d-b769-9c979388af60" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="7856336e-01"

vim /etc/fstab

UUID=64f2822e-44c1-498d-b769-9c979388af60 /laosong ext4 defaults 0 0
UUID=28058c5e-c121-4147-8c2d-201c29c5b468 /laosongaaa ext4 defaults 0 0
UUID=ba5f749c-cbee-4baf-addc-4b45ddb1653b /media/laosong ext4 defaults 0 0
UUID=1612f340-31e0-44ac-9c19-007abab828b1 /media/song ext4 defaults 0 0


reboot
df -h

https://gnu-linux.readthedocs.io/zh/latest/Chapter02/00_fstab.html
```

| **序号** | **字段**      | **说明**                                                     |
| -------- | ------------- | ------------------------------------------------------------ |
| ①        | <file system> | 要挂载分区的文件系统。此处建议使用UUID，可以使用`blkid`命令查询分区文件系统的UUID。 |
| ②        | <dir>         | 文件系统的挂载位置。您可以自己创建新的挂载位置，例如本文中创建的/test01和/test02。 |
| ③        | <type>        | 要挂载分区的文件系统类型。您可以使用`blkid`命令查询分区的文件系统类型。 |
| ④        | <options>     | 挂载时使用的参数，一般情况下使用defaults参数。如果需要使用多个参数，通过英文逗号（,）分隔，例如`defaults,noatime`。对于<options>参数的更多说明，请参见[fstab说明](https://wiki.debian.org/fstab)。选择不同的挂载参数可以满足您对文件系统的数据安全性以及性能的要求。更多信息，请参见[使用mount命令挂载ext4文件系统](https://help.aliyun.com/zh/ecs/use-cases/to-mount-an-ext4-file-system-using-the-mount-command)。 |
| ⑤        | <dump>        | dump工具是否对这个文件系统进行备份。0：表示忽略。1：表示进行备份。一般情况下不使用dump工具，可以设置为0。 |
| ⑥        | <pass>        | fsck检查文件系统的优先级。0：表示不检查文件系统。1：如果需要检查，根目录（/）对应的文件系统设置为1。2：如果需要检查，非根目录对应的其他文件系统设置为2。一般情况下，可以设置为0。 |

## 第二种 这个是我常用的

```bash
mkdir /media/laosong
vim /etc/rc.local
mount /dev/sda1 /media/laosong
```