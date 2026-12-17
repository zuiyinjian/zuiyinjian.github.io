---
date: '2026-06-26T15:41:26+08:00'
draft: true
title: '玩客云搭建WordPress环境（lnmp）教程'
slug: onecloud-wordpress-lnmp
tags: ['玩客云', 'WordPress', 'LNMP', 'OneCloud']
categories: ['玩客云']
---

玩客云吃灰好久了，最近想把它利用起来跑个小站，就把 LNMP 环境从头搭了一遍。过程不复杂，但每一步都有点小细节，我顺手记下来，既是备忘，也给想折腾的朋友省点时间。

## 准备环境

环境：Linux aml-s812 5.9.0-rc7-aml-s812 #20.10 SMP Sun Nov 22 13:29:35 CST 2020 armv7l armv7l armv7l GNU/Linux

其他：一个不需要太聪明的大脑以及一点点时间和一点点耐心。真的，有这两样就够了。

## 装软件这一步

### 先登上去

SSH 连到玩客云，剩下的都在终端里敲。

### 先把软件源更新了

更新软件信息和更新软件：

```bash
apt update
apt upgrade -y
```

### nginx，一句话的事

```bash
apt-get -y install nginx
```

然后就安装成功了。

浏览器输入玩客云 ip 地址我这里是：<内网IP>

### php7.4 这一大串

复制回车运行，然后等就行，别急：

```bash
apt install -y php7.4 php7.4-fpm php7.4-mysql php7.4-gd php7.4-curl php7.4-mbstring php7.4-xml php7.4-xmlrpc php7.4-json php7.4-zip php7.4-intl php7.4-xsl
```

```bash
php -v
```

查询版本号，确认装上了。

### MariaDB 数据库

```bash
apt install -y mariadb-server
```

```bash
mysql -v
```

查一下版本号，心里有底。

## 开始配置

### 配置 nginx，改这几个地方

首先输入 vim /etc/nginx/sites-enabled/default，打开nginx配置文件：

```bash
vim /etc/nginx/sites-enabled/default
```

在44行前面添加index.php，56行和60行以及63行去除行头#号。

改完先测一下配置对不对，输入 nginx -t：

```bash
root@aml-s812:~# nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

看到这两行就表示没问题，可以放心重启了：

```bash
service nginx restart
```

再新建个测试页面文件（后面记得删掉，别留着）：

```bash
echo "<?php phpinfo(); ?>">/var/www/html/info.php
```

浏览器打开 ip/info.php 就可以看到php的相关信息了。

### 配置 MariaDB

#### 安全设置，一路跟着提示走

输入 mysql_secure_installation：

```
NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MariaDB to secure it, we'll need the current
password for the root user.  If you've just installed MariaDB, and
you haven't set the root password yet, the password will be blank,
so you should just press enter here.

Enter current password for root (enter for none):
```

建议所有人都运行此脚本的所有部分，服务器在生产中使用，请仔细阅读每一步。

大概意思是：为了登录 MariaDB 并确保其安全，需要当前 root 用户的密码。我们刚刚装完，还没设密码，所以直接回车。

```
Setting the root password ensures that nobody can log into the MariaDB
root user without the proper authorisation.

You already have a root password set, so you can safely answer 'n'.

Change the root password? [Y/n]
```

设置 root 密码可以防止别人未经授权登进来。我输入 y 设了一个简单又好记的密码，我这里是<密码>。

```
By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n]
```

匿名用户只适合测试用，进生产环境前得删掉。删除匿名用户？[是/否] y，删就完了。

```
Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n]
```

root 默认只能从 localhost 连，防止别人从网上猜密码。但咱这是内网玩具机，方便修改，所以不允许根用户远程登录？[是/否] 我选 n。

```
By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n]
```

那个 test 数据库也是测试用的，删除测试数据库并访问它？[是/否] 我填的 n，反正没什么用，想删直接删也行。

```
Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? [Y/n]
```

最后重新加载特权表，让刚才的改动立即生效。现在重新加载特权表吗？[是/否] y。

#### 账户设置，加个能远程登录的 root

直接输入 mysql 登录：

```bash
mysql
```

查询用户表：

```sql
select User,host from mysql.user;
```

使用 mysql 数据库，然后授权：

```sql
use mysql;
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '<密码>' WITH GRANT OPTION;
ALTER USER 'root'@'%' IDENTIFIED BY '<密码>';
ALTER USER 'root'@'localhost' IDENTIFIED BY '<密码>';
update user set plugin = 'mysql_native_password' where user = 'root';
```

添加一个可以从任何地址登录的 root 账户，密码建议复杂一点。

刷新一下：

```sql
flush privileges;
```

刷新后退出：

```bash
exit
```

```bash
vim /etc/mysql/mariadb.conf.d/50-server.cnf
```

把29行 bind-address = 127.0.0.1 改为 bind-address = 0.0.0.0，不然外面连不进来。

```bash
systemctl restart mysql
```

重启 MariaDB 让配置生效。

#### 远程连一下 MySQL

```bash
mysql -u root -p -h <内网IP>
```

拿 cmd 连接看看，能连上就说明成了。

### 新增 wordpress 账户

这块我还没填完，先留个位置。下面先把前面踩过的坑记一下。

最后顺手记几条踩坑心得：

- nginx 那个配置文件改完一定先 `nginx -t` 再重启，别省这一步，配错了网站直接打不开。
- `info.php` 这种测试页面测完记得删，放着等于把服务器信息挂在外面。
- MariaDB 的 bind-address 不改，`root@%` 加了也连不上，我就卡在这过一会儿。

整套弄下来其实就是耐心活，照着敲基本不会出问题😂
