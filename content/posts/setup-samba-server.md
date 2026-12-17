---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '搭建Samba文件共享服务器'
tags: ['Linux', 'Samba', '文件共享']
categories: ['Linux']
slug: setup-samba-server
---

家里几台设备要互传文件，挨个插 U 盘实在太麻烦，我干脆找了台常开的机器搭了个 Samba，把硬盘挂出去当共享盘。下面是我配的过程，顺手把权限那段坑也记下来了😂

## 搭建 Samba 文件共享服务器，把硬盘挂到局域网里

1. 先把 samba 装上

```bash
sudo apt-get -y install samba
```

1. 建几个共享目录

```bash
mkdir -p /share/public
vim file.txt
mkdir -p /share/files
```

1. 建 samba 用户（这步别忘了）

```bash
useradd <用户名>
smbpasswd -a <用户名>
```

1. 改 smb.conf，重点都在这一段

/media/<用户名>

```text
$ vim /etc/samba/smb.conf 

root@Server02:/etc/samba# vim smb.conf
自定义共享模块可以复制配置文件里现成的，节约时间
[public] #共享名称
   comment = public #共享描述
   path = /share/public #共享路径
   browseable = yes  #允许该共享可以被其他用户查看 隐藏共享，默认yes
   read only = yes #开启只读
   guest ok = yes #允许匿名用户登录

[files]
   comment = files
   path = /share/files
   browseable = yes
   guest ok = no
   create mask = 660 #设置上传文件的默认权限
   directory mask = 770 #设置创建目录的默认权限
   valid users = zhangsan, wangwu  #允许访问的用户
   admin users = zhangsan #该共享的管理者
   writable = no #不允许写入
   write list = zhangsan, wangwu #允许写入该共享的用户
   
   
  vim /etc/samba/smb.conf
   [video]
   # 共享文件夹备注
   comment = video
   # 文件夹的真实路径
   path = /media/<用户名>/video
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
   
   [<用户名>downloads]
   # 共享文件夹备注
   comment = downloads
   # 文件夹的真实路径
   path = /media/<用户名>/downloads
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
   
   //最终 方便的 可用的
   [<用户名>]
   comment = <用户名> # 共享文件夹备注
   path = /media/<用户名> # 文件夹的真实路径
   browseable = yes # 局域网内是否可见
   read only = no # 是否只读
   create mask = 0755 # 新建文件的权限
   directory mask = 0755 # 文件夹的权限
```

1. 

```bash
root@Server02:~# chmod 777 /share/files/ #设置777权限，使用户能够进入，并且可以创建文件
root@Server02:~# chown zhangsan /share/files/ #设置共享目录的所有者为zhangsan
root@Server02:~# chmod o+t /share/files #设置t权限，与配置文件选项create mask配合使用，使wangwu不能查看和删除别人的文件，但是此番修改导致zhangsan不能查看别人的文件了，可以删除别人的文件。针对此问题有两种解决方法
第一种：
可以在smb.conf配置文件中添加admin users = zhangsan 这个选项，使zhangsan成为共享目录的管理员

第二种：
groupadd admin
chown :admin /share/files/
chmod g+s /share/files/
gpasswd -a zhangsan admin
比赛中推荐第一种，省时间，如果觉得第一种太过简单，不好理解，可以使用第二种

由于本人能力有限，只能想到这两种方法，如果大家有其他的方法可以私下和我交流
```

重启一下服务：

```bash
root@Server02:/share/files# systemctl restart smbd.service
```

测试能不能连上：

```bash
root@Client:~# smbclient //<内网IP>/files -U zhangsan

大家也可以用 Windows 测试，更直观
```

折腾完就一点体会：Samba 真正难的不是装，是权限。`create mask`、`directory mask`、`valid users` 这几个得和 `chmod` 对上，不然要么谁都能写，要么死活传不上去。我最后选了配置文件里 `admin users` 那条路，省事😂
