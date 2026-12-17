---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: 'Debian/Ubuntu 完全卸载删除 Docker'
tags: ['Linux', 'Docker', '卸载', 'Debian']
categories: ['Linux']
---

卸载 Docker 的命令如下：

```bash
# 卸载Docker CE
sudo apt-get purge docker-ce
# 卸载Docker EE
sudo apt-get purge docker-ee
# 删除Docker镜像、容器、数据卷等文件
sudo rm -rf /var/lib/docker
```

在完成这些操作之后，运行以下命令检查系统中是否还存在 docker 文件：

```bash
sudo find / -name '*docker*'
```

可能仍然存在一些 docker 文件。这个时候，你可以执行一下删除操作，再次进行卸载。

删除安装时自动安装的所有包

```bash
sudo apt-get autoremove docker docker-ce docker-engine docker.io containerd runc
```

查看是否还有没卸载干净的 docker 包

```bash
dpkg -l | grep docker
```

卸载相应的包

```bash
sudo apt-get autoremove docker-ce-*
```

删除 docker 的相关配置和目录

```bash
sudo rm -rf /etc/systemd/system/docker.service.d
sudo rm -rf /var/lib/docker
sudo rm /etc/apparmor.d/docker
sudo groupdel docker
sudo rm -rf /var/run/docker.sock
```

确定 docker 卸载完毕

```bash
docker --version
```

最后可以再执行一遍检查：

```bash
sudo find / -name "*docker*" -exec `rm -rf` {} +
```

删除所有相关文件即可。
