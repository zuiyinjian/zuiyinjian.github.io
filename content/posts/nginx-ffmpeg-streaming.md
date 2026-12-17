---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: 'FFmpeg + Nginx 实现 B 站推流直播'
slug: nginx-ffmpeg-streaming
tags: ["FFmpeg", "Nginx", "直播", "B站", "推流"]
categories: ["工具软件"]
---

## 简介

本教程以 B 站为例，介绍如何利用一台云服务器实现 B 站不间断推流直播。其他直播平台的操作步骤大致相同，详细配置请参考各平台介绍。

## 硬件要求

一台云服务器（带宽最好 2M 以上）。

## 配置教程

### 搭建 nginx rtmp 服务器

操作步骤参考树莓派 FFmpeg 搭配 rtmp 服务器实现直播推流，也可以直接执行一键安装脚本：

```bash
sudo apt-get update
sudo apt install build-essential -y
sudo apt install libssl-dev -y
gcc --version
g++ --version


cd /usr/local
wget github.com/PCRE2Project/pcre2/releases/download/pcre2-10.40/pcre2-10.40.tar.gz
tar -zxf pcre2-10.40.tar.gz
cd pcre2-10.40
./configure
make
sudo make install
cd ..
wget http://zlib.net/zlib-1.2.13.tar.gz
tar -zxf zlib-1.2.13.tar.gz
cd zlib-1.2.13
./configure
make
sudo make install
cd ..
sudo apt install libssl-dev

wget https://nginx.org/download/nginx-1.24.0.tar.gz
wget https://nginx.org/download/nginx-1.22.1.tar.gz
tar zxf nginx-1.22.1.tar.gz
git clone https://mirror.ghproxy.com/https://github.com/winshining/nginx-http-flv-module.git
cd nginx-1.22.1
./configure --add-module=/usr/local/nginx-http-flv-module
make
sudo make install
```

### 获取 B 站推流码

传送门：https://link.bilibili.com/p/center/index#/my-room/start-live

点击**开始直播**即可获取推流码。

### 配置并启动 nginx

新增配置文件：

```bash
sudo vi /etc/nginx/conf/push.conf
```

填写 B 站推流的「服务器地址」和「串流秘钥」：

```text
push rtmp://live-push.bilivideo.com/live-bvc/?streamname=live_361173529_2744015&key=0deb63c629be39bb86d7de52c1a814c2&schedule=rtmp&pflag=1;# 不要忘了分号
```

如果需要推流到其他平台，可继续添加 push；多个推流地址之间注意用分号隔开。

修改 nginx 配置文件，加入如下配置：

```text
sudo vi /usr/local/nginx/conf/nginx.conf
rtmp {

    server {

        listen 1935;

        chunk_size 4000;

        application live {
                live on;
                record off;
                include /etc/nginx/conf/push.conf;
                }
        }
}
```

启动 nginx：

```bash
./usr/local/nginx/sbin/nginx
```

### 安装 FFmpeg

```bash
apt install ffmpeg
```

新增节目单文件 playlist.txt：

```bash
sudo vi playlist.txt
```

添加节目：

```text
file '/root/TomAndJerry/01.m4v'
file '/root/TomAndJerry/02.m4v'
file '/root/TomAndJerry/03.m4v'
file '/root/TomAndJerry/04.m4v'
```

启动 FFmpeg 开始推流：

```bash
ffmpeg -re -hide_banner -stream_loop -1 -f concat -safe 0 -i playlist.txt -c copy -f flv rtmp://127.0.0.1:1935/live/猫和老鼠1963【不停播】                                                                        
```

直播成功。
