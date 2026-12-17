---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: 'Debian/Ubuntu 完全卸载删除 Docker'
tags: ['Linux', 'Docker', '卸载', 'Debian']
categories: ['Linux']
---

前阵子想把一台机器上的 Docker 彻底清干净，结果发现这玩意儿比装的时候难缠多了——`purge` 一遍根本不够，镜像、数据卷、散落各处的目录，一个不留神就剩一堆残渣。干脆把整套命令捋一遍，下次照着来就行。

先来最基础那几下：把 Docker CE / EE 卸掉，镜像、容器、数据卷这些也一起端了。

```bash
# 卸载Docker CE
sudo apt-get purge docker-ce
# 卸载Docker EE
sudo apt-get purge docker-ee
# 删除Docker镜像、容器、数据卷等文件
sudo rm -rf /var/lib/docker
```

卸完我不放心，习惯再全盘搜一遍，看还有没有 docker 字眼漏网：

```bash
sudo find / -name '*docker*'
```

结果大概率还能翻出些残留。别慌，继续清就是——把安装时自动带上的那些包一起 autoremove 掉：

```bash
sudo apt-get autoremove docker docker-ce docker-engine docker.io containerd runc
```

再查一遍还有没有没卸干净的 docker 包：

```bash
dpkg -l | grep docker
```

有的话就接着卸，别手软：

```bash
sudo apt-get autoremove docker-ce-*
```

然后把相关的配置、目录、用户组这些零碎也扫干净：

```bash
sudo rm -rf /etc/systemd/system/docker.service.d
sudo rm -rf /var/lib/docker
sudo rm /etc/apparmor.d/docker
sudo groupdel docker
sudo rm -rf /var/run/docker.sock
```

到这儿差不多齐活了，跑一下版本命令确认，提示找不到命令就对了：

```bash
docker --version
```

最后我还会再来一发狠的，把全盘翻出来的 docker 文件一口气删掉：

```bash
sudo find / -name "*docker*" -exec `rm -rf` {} +
```

删完收工。踩坑心得：这活儿最忌讳"purge 完就当完事"，一定得用 `find /` 兜底查两遍，不然哪天又冒出个 `/var/lib/docker` 悄悄占着磁盘，查都不好查😂
