---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云 Docker 安装与配置'
slug: install-docker-arm
tags: ['Docker', '玩客云', 'ARM', 'Linux']
categories: ['玩客云']
---

## 使用脚本自动安装

```bash
curl -fsSL get.docker.com -o get-docker.sh

sudo sh get-docker.sh --mirror Aliyun
```

或者使用 APT 安装：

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

## 启动 Docker

```bash
systemctl start docker
systemctl enable docker
```

## 配置镜像加速器

编辑 `/etc/docker/daemon.json`：

```json
{
  "registry-mirrors": [
    "https://hub-mirror.c.163.com",
    "https://mirror.baidubce.com",
    "https://reg-mirror.qiniu.com/"
  ]
}
```

重启 Docker：

```bash
systemctl daemon-reload
systemctl restart docker
```

## 修改 Docker 数据目录

```json
{
  "data-root": "/media/laosong/dockerbak"
}
```

## 安装 Docker Compose

```bash
sudo curl -L https://mirror.ghproxy.com/https://github.com/docker/compose/releases/download/v2.29.2/docker-compose-linux-armv7 > /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```

## 可道云 (Kodbox) 安装

创建目录和配置：

```bash
mkdir kodbox && cd kodbox
vim db.env
```

`db.env`：

```bash
MYSQL_PASSWORD=
MYSQL_DATABASE=kodbox
MYSQL_USER=kodbox
```

`docker-compose.yml`：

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

启动：

```bash
docker compose up -d
docker compose down
docker ps
```

## WordPress 安装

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
      WORDPRESS_DB_HOST: laosong-mysql
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: <YOUR_PASSWORD>
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - ./wordpress:/var/www/html
```