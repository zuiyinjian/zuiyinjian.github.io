---
date: '2026-06-26T15:41:26+08:00'
draft: true
title: 'Debian/Ubuntu 使用源码编译安装 Nginx'
tags: ['Linux', 'Nginx', '源码编译', 'Debian']
categories: ['Linux']
---

## 前言

说起来 apt 一把就能装上 Nginx，但我这次偏要自己源码编译一遍😂 一是想按自己的需求把模块裁剪好，二是编译完那套目录结构清清楚楚，后面维护心里有数。

Nginx 是一款轻量级的 HTTP 服务器，也可以拿来做服务端的反向代理和负载均衡。Debian/Ubuntu 上直接 apt 当然可以，但这里主要讲怎么通过源码编译安装。我是在 Debian 上做的，Ubuntu 系统还没测过，理论上差不多，可参考。

## 环境准备，先把依赖装齐

### 1. 先更新一下软件包

```
apt update
```

### 2. gcc 编译器，编译总得有编译器

```
apt install -y build-essential
```

### 3. 正则库 pcre

```
apt install -y libpcre3 libpcre3-dev
```

### 4. zlib 压缩库

```
apt install -y zlib1g-dev
```

### 5. OpenSSL，HTTPS 靠它

```
apt install -y openssl libssl-dev
```

### 6. 防火墙先把 80/443 放行

```
ufw allow http
ufw allow https
```

这步我一开始差点忘了，结果装完怎么都访问不了，别学我。

### 7. 下载源码包（1.24.0）

```
wget https://nginx.org/download/nginx-1.24.0.tar.gz
```

> 想用更新的版本，去 Nginx 官网看最新版下载地址，复制过来替换就行。

### 8. 解压

```
tar -xf nginx-1.24.0.tar.gz
```

### 9. 进到源码目录

```
cd nginx-1.24.0
```

## 编译并安装，这步别乱改参数

### 1. 编译前的配置，整块复制粘贴就行

```
./configure \
--prefix=/usr/local/nginx \
--user=www-data \
--group=www-data \
--sbin-path=/usr/local/nginx/sbin/nginx \
--conf-path=/usr/local/nginx/nginx.conf \
--error-log-path=/var/log/nginx/error.log \
--http-log-path=/var/log/nginx/access.log \
--pid-path=/var/run/nginx.pid \
--lock-path=/var/run/nginx.lock \
--http-client-body-temp-path=/var/cache/nginx/client_temp \
--http-proxy-temp-path=/var/cache/nginx/proxy_temp \
--http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp \
--http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp \
--http-scgi-temp-path=/var/cache/nginx/scgi_temp \
--with-file-aio \
--with-threads \
--with-http_addition_module \
--with-http_auth_request_module \
--with-http_dav_module \
--with-http_flv_module \
--with-http_gunzip_module \
--with-http_gzip_static_module \
--with-http_mp4_module \
--with-http_random_index_module \
--with-http_realip_module \
--with-http_secure_link_module \
--with-http_slice_module \
--with-http_ssl_module \
--with-http_stub_status_module \
--with-http_sub_module \
--with-http_v2_module \
--with-mail \
--with-mail_ssl_module \
--with-stream \
--with-stream_realip_module \
--with-stream_ssl_module \
--with-stream_ssl_preread_module
```

这一长串参数我建议整块粘，别手抖删一个反斜杠。跑完会输出一大段，关键的几行长这样：

```
Configuration summary
+ using threads
+ using system PCRE library
+ using system OpenSSL library
+ using system zlib library

nginx path prefix: "/usr/local/nginx"
nginx binary file: "/usr/local/nginx/sbin/nginx"
nginx modules path: "/usr/local/nginx/modules"
nginx configuration prefix: "/usr/local/nginx"
nginx configuration file: "/usr/local/nginx/nginx.conf"
nginx pid file: "/var/run/nginx.pid"
nginx error log file: "/var/log/nginx/error.log"
nginx http access log file: "/var/log/nginx/access.log"
nginx http client request body temporary files: "/var/cache/nginx/client_temp"
nginx http proxy temporary files: "/var/cache/nginx/proxy_temp"
nginx http fastcgi temporary files: "/var/cache/nginx/fastcgi_temp"
nginx http uwsgi temporary files: "/var/cache/nginx/uwsgi_temp"
nginx http scgi temporary files: "/var/cache/nginx/scgi_temp"
```

看到这些路径跟你预期的一致，就可以放心往下走了。

### 2. make 编译并安装，然后等

```
make && make install
```

## 系统配置，让 nginx 像正规服务一样跑

### 1. 先把 nginx 命令加进 PATH

编辑系统变量配置文件：

```
nano /etc/profile
```

在文件底部添加下方内容：

```
# Nginx 环境变量
PATH=$PATH:/usr/local/nginx/sbin
export PATH
```

### 2. 保存退出：Ctrl+O 保存，Ctrl+X 退出

别加完就关，没保存等于白改。

### 3. 刷新一下环境变量

```
source /etc/profile
```

不刷新的话 `nginx` 命令还是找不到，我就在这卡过一下。

### 4. 建个 systemd 服务，方便开机自启

```
nano /usr/lib/systemd/system/nginx.service
```

插入以下内容后保存并退出：

```
[Unit]
Description=Nginx
After=network-online.target remote-fs.target nss-lookup.target
Wants=network-online.target

[Service]
Type=forking
PIDFile=/var/run/nginx.pid
ExecStart=/usr/local/nginx/sbin/nginx
ExecReload=/usr/local/nginx/sbin/nginx -s reload
ExecStop=/usr/local/nginx/sbin/nginx -s quit
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

### 5. 让 systemctl 认识这个新服务

```
systemctl daemon-reload
```

### 6. 设成开机自启

```
systemctl enable nginx
```

## 初始化配置，把目录和主配置文件搭起来

### 1. 缓存目录

```
mkdir -p /var/cache/nginx/client_temp
```

### 2. 虚拟主机配置目录（sites-available）

```
mkdir -p /usr/local/nginx/sites-available
```

### 3. 启用的站点目录（sites-enabled）

```
mkdir -p /usr/local/nginx/sites-enabled
```

### 4. 网站根目录

```
mkdir -p /www/wwwroot
```

### 5. 证书目录

```
mkdir -p /www/cert
```

### 6. 老配置先备份，别直接覆盖

```
mv /usr/local/nginx/nginx.conf /usr/local/nginx/nginx.conf.bak
```

### 7. 写一份新的 nginx.conf

```
nano /usr/local/nginx/nginx.conf
```

插入以下代码，里面该调的参数我都写了注释，照着改就行：

```
# 定义 nginx 运行用户
user www-data;
# pid 文件路径
pid /var/run/nginx.pid;
# 运行进程数（建议设置为等于 CPU 线程数）
worker_processes 2;
# 最大打开文件数
worker_rlimit_nofile 65535;

events {
    # Nginx 事件处理模型
    use epoll;
    # 同时接收多个新连接
    multi_accept on;
    # 单个进程允许的客户端最大连接数
    worker_connections 65535;
}

http {
    # 默认编码
    charset utf-8;
    # 开启文件的高效传输模式
    sendfile on;
    # 激活 TCP_CORK socket（阻塞住此头部数据，与之后的 sendfile 数据一同发送，优化吞吐性能）
    tcp_nopush on;
    # 小的数据包不等待直接传输
    tcp_nodelay on;
    # 保持链接超时设定（实现服务器与客户端之间的长连接，减少系统对TCP连接的建立和销毁的开销）
    keepalive_timeout 65;
    # 隐藏 Nginx 版本号
    server_tokens off;
    # 设定文件不存在的错误是否写入日志
    log_not_found off;
    # 哈希的最大值，影响散列表的冲突率，值越大消耗内存越多，但散列 key 的冲突率会降低。
    types_hash_max_size 2048;
    # 设置每个散列桶占用的内存大小
    types_hash_bucket_size 64;
    # 限制上传文件的大小
    client_max_body_size 128M;

    # MIME 媒体类型配置
    include mime.types;
    default_type application/octet-stream;

    # 日志配置
    # 全局访问日志文件
    access_log /var/log/nginx/access.log;
    # 全局错误日志文件和记录级别设定
    error_log /var/log/nginx/error.log warn;

    # SSL 会话复用配置（TTPS性能优化）
    # 指定客户端可以重用会话参数的时间
    ssl_session_timeout 1d;
    # SSL session 缓存区大小（1M缓存可容纳4000个会话）
    ssl_session_cache shared:SSL:10m;
    # 关闭浏览器的 Session Ticket 缓存
    ssl_session_tickets off;

    # SSL 安全配置
    # 允许的 SSL 协议
    ssl_protocols TLSv1.2 TLSv1.3;
    # SSL 加密套件
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;

    # 加载其他配置文件
    include /etc/nginx/conf.d/*.conf;

    # 加载启用的站点配置文件
    include /etc/nginx/sites-enabled/*;
}
```

### 8. nginx -t 验一下配置

```
nginx -t
```

输出长这样：

```
nginx: the configuration file /usr/local/nginx/nginx.conf syntax is ok
nginx: configuration file /usr/local/nginx/nginx.conf test is successful
```

### 9. 启动 nginx

```
systemctl start nginx
```

### 10. 看一眼运行状态

```
systemctl status nginx
```

### 11. 装完了，新建站点照这个来

#### （1）在 sites-available 建个配置文件

```
nano /usr/local/nginx/sites-available/test.conf
```

#### （2）在 sites-enabled 做个软链接启用站点

```
ln -s /usr/local/nginx/sites-available/test.conf /usr/local/nginx/sites-enabled/test.conf
```

#### （3）测一下配置

```
nginx -t
```

#### （4）reload 一下生效

```
systemctl reload nginx
```

源码编译听着唬人，其实顺下来就是：装依赖 → configure → make → 写 systemd → 配 nginx.conf，一路敲下去就行。我的教训是两点：configure 那串参数别乱删，`nginx -t` 每次改完配置都跑一遍。别嫌烦，这比出错后满地找原因省事多了😂
