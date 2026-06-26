---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云搭建WordPress环境（lnmp）教程'
slug: onecloud-wordpress-lnmp
tags: ['玩客云', 'WordPress', 'LNMP', 'OneCloud']
categories: ['玩客云']
---

## 准备环境

环境：Linux aml-s812 5.9.0-rc7-aml-s812 #20.10 SMP Sun Nov 22 13:29:35 CST 2020 armv7l armv7l armv7l GNU/Linux

其他：一个不需要太聪明的大脑以及一点点时间和一点点耐心

## 安装软件

### 登录玩客云

### 更新

更新软件信息和更新软件

```bash
apt update
apt upgrade -y
```

### 安装nginx

```bash
apt-get -y install nginx
```

然后就安装成功了

输入玩客云ip地址我这里是：10.0.0.109

### 安装php7.4

复制回车运行，然后等

```bash
apt install -y php7.4 php7.4-fpm php7.4-mysql php7.4-gd php7.4-curl php7.4-mbstring php7.4-xml php7.4-xmlrpc php7.4-json php7.4-zip php7.4-intl php7.4-xsl
```

```bash
php -v
```

查询版本号

### 安装MariaDB

```bash
apt install -y mariadb-server
```

```bash
mysql -v
```

查询版本号

## 配置环境

### 配置nginx

首先输入 vim /etc/nginx/sites-enabled/default，打开nginx配置文件

```bash
vim /etc/nginx/sites-enabled/default
```

在44行前面添加index.php，56行和60行以及63行去除行头#号

输入 nginx -t

```bash
root@aml-s812:~# nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

表示没有问题

重新启动nginx

```bash
service nginx restart
```

新建测试页面文件（后面记得删除）

```bash
echo "<?php phpinfo(); ?>">/var/www/html/info.php
```

浏览器打开 ip/info.php 就可以看到php的相关信息了

### 配置MariaDB

#### 安全设置

输入 mysql_secure_installation

```
NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
      SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

In order to log into MariaDB to secure it, we'll need the current
password for the root user.  If you've just installed MariaDB, and
you haven't set the root password yet, the password will be blank,
so you should just press enter here.

Enter current password for root (enter for none):
```

注意：建议所有人都运行此脚本的所有部分

服务器在生产中使用！请仔细阅读每一步！

为了登录MariaDB以确保其安全，我们需要当前根用户的密码。如果你刚刚安装了MariaDB，您尚未设置根密码，密码将为空，所以你应该在这里按回车键。

输入root用户的当前密码（输入无）：我们刚刚安装，没有密码直接回车

```
Setting the root password ensures that nobody can log into the MariaDB
root user without the proper authorisation.

You already have a root password set, so you can safely answer 'n'.

Change the root password? [Y/n]
```

设置root密码可以确保任何人都无法登录MariaDB未经适当授权的root用户。您已经设置了根密码，因此可以安全地回答"n"。

更改根密码？[是/否]

输入y设置一个简单而且你记得住的密码，我这里是P@ssW0

```
By default, a MariaDB installation has an anonymous user, allowing anyone
to log into MariaDB without having to have a user account created for
them.  This is intended only for testing, and to make the installation
go a bit smoother.  You should remove them before moving into a
production environment.

Remove anonymous users? [Y/n]
```

默认情况下，MariaDB安装有匿名用户，允许任何人登录MariaDB而无需为其创建用户帐户。这仅用于测试和安装。你应该在进入生产环境前把它们取下来。

删除匿名用户？[是/否] y 删除就完了

```
Normally, root should only be allowed to connect from 'localhost'.  This
ensures that someone cannot guess at the root password from the network.

Disallow root login remotely? [Y/n]
```

通常，root用户只能从"localhost"连接。这确保有人无法从网络中猜到根密码。

不允许根用户远程登录？[是/否] n 方便修改

```
By default, MariaDB comes with a database named 'test' that anyone can
access.  This is also intended only for testing, and should be removed
before moving into a production environment.

Remove test database and access to it? [Y/n]
```

默认情况下，MariaDB附带一个名为"test"的数据库，任何人都可以访问。这也仅用于测试，应在进入生产环境之前移除。

删除测试数据库并访问它？[是/否] n 没有用直接删除

```
Reloading the privilege tables will ensure that all changes made so far
will take effect immediately.

Reload privilege tables now? [Y/n]
```

重新加载特权表将确保迄今为止所做的所有更改将立即生效。

现在重新加载特权表吗？[是/否] y

#### 账户设置

直接输入mysql直接登录

```bash
mysql
```

查询用户表

```sql
select User,host from mysql.user;
```

使用mysql数据库

```sql
use mysql;
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY '6166b2002fdcb5df' WITH GRANT OPTION;
ALTER USER 'root'@'%' IDENTIFIED BY '6166b2002fdcb5df';
ALTER USER 'root'@'localhost' IDENTIFIED BY 'P@ssW0rd';
update user set plugin = 'mysql_native_password' where user = 'root';
```

添加一个可以从任何地址登录的root账户，密码建议复杂一点

```sql
flush privileges;
```

刷新后退出

```bash
exit
```

```bash
vim /etc/mysql/mariadb.conf.d/50-server.cnf
```

把29行 bind-address = 127.0.0.1 改为 bind-address = 0.0.0.0

```bash
systemctl restart mysql
```

重启MariaDB

#### 远程连接MySQL

```bash
mysql -u root -p -h 10.0.0.109
```

拿cmd连接看看

### 新增wordpress账户