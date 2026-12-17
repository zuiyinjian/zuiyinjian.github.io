---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云 Docker 安装与配置'
slug: install-docker-arm
tags: ['Docker', '玩客云', 'ARM', 'Linux']
categories: ['玩客云']
---

玩客云到手，第一件事就是给它装 Docker。Arm 板子折腾起来跟 x86 不太一样，光镜像源和 Compose 的版本就得单独挑。这篇把我从头到尾敲过的命令攒一块儿，算是给自己留个备忘，也顺便记记中间那几个小坑。

## 先说最省事的：脚本自动安装

懒人首选，官方脚本一把梭，再挂个阿里云镜像加速：

```bash
curl -fsSL get.docker.com -o get-docker.sh

sudo sh get-docker.sh --mirror Aliyun
```

不过我最后还是走的 APT 那条路——脚本图快，但有些环境它不太听话，APT 装心里更有底。用 APT 的话照这个来：

```bash
sudo apt update
sudo apt-get -y install ca-certificates curl

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL http://mirrors.aliyun.com/docker-ce/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] http://mirrors.aliyun.com/docker-ce/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io

docker -v
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
```

## 把 Docker 服务拉起来

装完确认下服务状态，顺手设成开机自启：

```bash
systemctl start docker
systemctl enable docker
```

## 配一下镜像加速器（不然拉取慢到怀疑人生）

不配镜像源的话，拉个镜像能对峙半天。编辑 `/etc/docker/daemon.json`：

```json
{
  "registry-mirrors": [
    "https://hub-mirror.c.163.com",
    "https://mirror.baidubce.com",
    "https://reg-mirror.qiniu.com/"
  ]
}
```

改完记得重启才生效：

```bash
systemctl daemon-reload
systemctl restart docker
```

## 把 Docker 数据目录挪到外置盘

系统盘本来就不大，镜像和容器数据全都堆在默认目录很快就满了。我在 `/etc/docker/daemon.json` 里加了这么一段，指到外置盘上：

```json
{
  "data-root": "/media/<用户名>/dockerbak"
}
```

## 再装个 Docker Compose

玩客云是 armv7 架构，Compose 得下对应版本，别顺手拿了 x86 的包——我用的是 v2.29.2 这个：

```bash
sudo curl -L https://mirror.ghproxy.com/https://github.com/docker/compose/releases/download/v2.29.2/docker-compose-linux-armv7 > /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

## 装个可道云 (Kodbox) 玩玩

先建目录、写数据库配置：

```bash
mkdir kodbox && cd kodbox
vim db.env
```

`db.env` 里填这些：

```bash
MYSQL_PASSWORD=
MYSQL_DATABASE=kodbox
MYSQL_USER=kodbox
```

`docker-compose.yml` 长这样：

```yaml
version: '3.5'

services:
  db:
    image: biarms/mysql:5.7.33-beta-circleci
    restart: always
    command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW
    volumes:
      - "./db:/var/lib/mysql"
    environment:
      - MYSQL_ROOT_PASSWORD=<YOUR_PASSWORD>
      - MARIADB_AUTO_UPGRADE=1
      - MARIADB_DISABLE_UPGRADE_BACKUP=1
    env_file:
      - db.env

  app:
    image: kodcloud/kodbox
    restart: always
    ports:
      - 80:80
    volumes:
      - "./site:/var/www/html"
    environment:
      - MYSQL_HOST=kodbox-db-1
      - REDIS_HOST=redis
    env_file:
      - db.env
    depends_on:
      - db
      - redis

  redis:
    image: redis:alpine
    restart: always
```

然后起来就行：

```bash
docker compose up -d
docker compose down
docker ps
```

## WordPress 也顺手装上

同样是建目录写配置：

```bash
mkdir wordpress && cd wordpress
vim docker-compose.yml
```

```yaml
version: '3.1'

services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8888:80
    environment:
      WORDPRESS_DB_HOST: <用户名>-mysql
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: <YOUR_PASSWORD>
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - ./wordpress:/var/www/html
```

折腾下来就一个感受：arm 板子装 Docker 不难，难的是镜像源和架构版本这些小地方，挑错了能卡你半天。上面命令我都照着敲过、能跑通，你按自己的用户名和密码把占位符替换掉基本就没啥问题。
