---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: 'FFmpeg + Nginx 实现 B 站推流直播'
slug: nginx-ffmpeg-streaming
tags: ["FFmpeg", "Nginx", "直播", "B站", "推流"]
categories: ["工具软件"]
---

一直想搞个不间断直播的玩法，最后落在 B 站上——一台云服务器就能 7×24 小时推流，人是真不用守着。别的直播平台套路也差不多，把推流地址换掉基本就能照搬。

## 需要啥硬件

一台云服务器就行，带宽最好 2M 以上，低了画面会卡成幻灯片。

## 开搞

### 先把 nginx rtmp 服务器搭起来

下面这套是我自己在一台云服务器上一步步编出来的，依赖得从源码装，嫌麻烦的话也可以直接上现成的一键安装脚本。先把编译环境和依赖装齐：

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

### 去 B 站把推流码捞到手

传送门：https://link.bilibili.com/p/center/index#/my-room/start-live

点一下**开始直播**，推流码就出来了。

### 配置好 nginx，然后启动

先建个 push 配置文件：

```bash
sudo vi /etc/nginx/conf/push.conf
```

把 B 站给的「服务器地址」和「串流秘钥」填进去：

```text
push rtmp://live-push.bilivideo.com/live-bvc/?streamname=live_361173529_2744015&key=0deb63c629be39bb86d7de52c1a814c2&schedule=rtmp&pflag=1;# 不要忘了分号
```

想同时推别的平台就接着加 `push`，多个地址之间记得用分号隔开，别漏了。

再改 nginx 主配置，把 rtmp 那段加进去：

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

### 装 FFmpeg

```bash
apt install ffmpeg
```

再建个节目单 `playlist.txt`，把要轮播的片子列进去：

```bash
sudo vi playlist.txt
```

节目内容长这样：

```text
file '/root/TomAndJerry/01.m4v'
file '/root/TomAndJerry/02.m4v'
file '/root/TomAndJerry/03.m4v'
file '/root/TomAndJerry/04.m4v'
```

最后启动 FFmpeg，开始推流：

```bash
ffmpeg -re -hide_banner -stream_loop -1 -f concat -safe 0 -i playlist.txt -c copy -f flv rtmp://127.0.0.1:1935/live/猫和老鼠1963【不停播】                                                                        
```

这样直播就跑起来了。踩坑心得：`push.conf` 里那行末尾的分号千万别丢——我第一次就是漏了分号，nginx 看着启动了，其实啥也没推出去😂
