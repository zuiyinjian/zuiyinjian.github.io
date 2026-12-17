---
date: '2026-06-26T15:41:26+08:00'
draft: true
title: '玩客云 Docker 及 Gitea 数据迁移到外置硬盘完整记录'
slug: onecloud-docker-gitea-migration
tags: ['玩客云', 'Docker', 'Gitea', '数据迁移', 'OneCloud']
categories: ['玩客云']
---

玩客云自带的那点 eMMC 实在不够折腾，跑着跑着 Docker 就快把盘占满了😂 干脆买块外接硬盘，把 Docker 和 Gitea 的数据都搬过去。整个过程我边做边记，留个完整档，省得以后再迁移又从头摸索。

## 一、先把环境交代清楚

| 项目           | 详情              |
| :------------- | :---------------- |
| 设备           | 玩客云 (OneCloud) |
| 操作系统       | Armbian / Debian  |
| 外置硬盘挂载点 | `/media/<用户名>`  |
| 硬盘格式       | ext4              |
| 面板工具       | 1Panel            |
| 迁移日期       | 2026-06-23        |

------

## 二、动手前先看磁盘长啥样

```bash
root@onecloud:~# lsblk
NAME         MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda            8:0    0 465.8G  0 disk
├─sda1         8:1    0   200M  0 part
└─sda2         8:2    0 465.6G  0 part
mmcblk1      179:0    0   7.3G  0 disk
├─mmcblk1p1  179:1    0   256M  0 part /boot
└─mmcblk1p2  179:2    0     7G  0 part /var/log.hdd
                                       /
```

```bash
root@onecloud:~# blkid /dev/sda1
/dev/sda1: UUID="<UUID>" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="<UUID>"
```

------

## 三、新硬盘：分区、格式化、自动挂载

### 3.1 重新分区，旧分区表清掉

```bash
sudo fdisk /dev/sda
```

交互操作就照这个敲：

| 输入    | 说明                     |
| :------ | :----------------------- |
| `g`     | 创建新的空 GPT 分区表    |
| `n`     | 新建分区                 |
| `Enter` | 使用默认分区号（1）      |
| `Enter` | 使用默认起始扇区         |
| `Enter` | 使用默认结束扇区（整盘） |
| `w`     | 写入分区表并退出         |

```bash
sudo partprobe /dev/sda   # 刷新分区表
```

### 3.2 格式化成 ext4

```bash
sudo mkfs.ext4 /dev/sda1
```

### 3.3 建目录，手动挂一次

```bash
sudo mkdir -p /media/<用户名>
sudo mount /dev/sda1 /media/<用户名>
df -h /media/<用户名>   # 验证挂载
```

### 3.4 拿 UUID，写进 fstab 开机自动挂

```bash
sudo blkid /dev/sda1
# 输出: UUID="<UUID>" ...
```

编辑 `/etc/fstab`：

```bash
sudo nano /etc/fstab
```

在文件末尾添加以下内容：

```
UUID=<UUID>  /media/<用户名>  ext4  defaults,noatime  0  2
```

验证配置：

```bash
sudo mount -a   # 无报错则配置正确
```

### 3.5 权限放开

```bash
sudo chmod 777 /media/<用户名>
```

------

## 四、Docker 数据搬过去

### 4.1 先建个新家

```bash
sudo mkdir -p /media/<用户名>/docker_data
```

### 4.2 先把 Docker 停了

```bash
sudo systemctl stop docker.socket
sudo systemctl stop docker
sudo systemctl stop containerd
```

### 4.3 用 rsync 搬数据

```bash
sudo rsync -avP /var/lib/docker/ /media/<用户名>/docker_data/
```

### 4.4 告诉 Docker 新家在哪

```bash
sudo nano /etc/docker/daemon.json
```

写入以下内容：

```json
{
  "data-root": "/media/<用户名>/docker_data"
}
```

> 我原来里面还有其他配置（比如镜像加速器），这种情况就在 `{}` 内追加 `"data-root": "/media/<用户名>/docker_data"`，记得用逗号分隔，别把原来的配置冲掉。

### 4.5 启起来验一下

```bash
sudo systemctl start docker
docker info | grep "Docker Root Dir"
# 预期输出: Docker Root Dir: /media/<用户名>/docker_data

docker ps -a   # 检查所有容器状态
```

### 4.6 确认没问题再删旧的

```bash
sudo rm -rf /var/lib/docker
```

------

## 五、Gitea 也搬过去

### 5.1 先记下几个关键路径

| 项目       | 详情                                |
| :--------- | :---------------------------------- |
| 容器名     | `1Panel-gitea-7cy3`                 |
| 原数据目录 | `/opt/1panel/apps/gitea/gitea/data` |
| 新数据目录 | `/media/<用户名>/gitea_data`         |

### 5.2 建新目录

```bash
sudo mkdir -p /media/<用户名>/gitea_data
```

### 5.3 停容器

```bash
docker stop 1Panel-gitea-7cy3
```

### 5.4 还是 rsync

```bash
sudo rsync -avP /opt/1panel/apps/gitea/gitea/data/ /media/<用户名>/gitea_data/
```

### 5.5 旧目录改名备份，再做个软链接

```bash
sudo mv /opt/1panel/apps/gitea/gitea/data /opt/1panel/apps/gitea/gitea/data.bak
sudo ln -s /media/<用户名>/gitea_data /opt/1panel/apps/gitea/gitea/data
```

### 5.6 启动并验证

```bash
docker start 1Panel-gitea-7cy3
docker logs 1Panel-gitea-7cy3 --tail 30
```

验证软链接：

```bash
ls -l /opt/1panel/apps/gitea/gitea/data
# 应显示: lrwxrwxrwx ... /media/<用户名>/gitea_data
```

验证网页访问：

```
http://<内网IP>:3000
```

### 5.7 确认无误后清理

```bash
sudo rm -rf /opt/1panel/apps/gitea/gitea/data.bak
```

------

## 六、最后过一遍验证清单

| 检查项           | 验证命令                                  | 预期结果                         |
| :--------------- | :---------------------------------------- | :------------------------------- |
| 硬盘挂载         | `df -h /media/<用户名>`                    | 显示磁盘容量                     |
| 开机自动挂载     | `cat /etc/fstab | grep <用户名>`           | 显示 UUID 配置                   |
| Docker 根目录    | `docker info | grep "Docker Root Dir"`    | `/media/<用户名>/docker_data`     |
| Docker 容器状态  | `docker ps -a`                            | 容器正常运行                     |
| Gitea 数据软链接 | `ls -l /opt/1panel/apps/gitea/gitea/data` | 指向 `/media/<用户名>/gitea_data` |
| Gitea 网页访问   | 浏览器访问 `http://IP:3000`               | 页面正常加载                     |

------

## 七、万一翻车怎么退回来

### 7.1 Docker 回滚

```bash
# 1. 停止 Docker
sudo systemctl stop docker

# 2. 恢复配置文件
sudo nano /etc/docker/daemon.json
# 删除 "data-root" 行或恢复原配置

# 3. 恢复数据目录
sudo mv /var/lib/docker.bak /var/lib/docker

# 4. 启动 Docker
sudo systemctl start docker
```

### 7.2 Gitea 回滚

```bash
# 1. 停止容器
docker stop 1Panel-gitea-7cy3

# 2. 删除软链接
sudo rm /opt/1panel/apps/gitea/gitea/data

# 3. 恢复旧数据
sudo mv /opt/1panel/apps/gitea/gitea/data.bak /opt/1panel/apps/gitea/gitea/data

# 4. 启动容器
docker start 1Panel-gitea-7cy3
```

------

## 八、操作流水账

| 时间       | 操作                                           | 状态 |
| :--------- | :--------------------------------------------- | :--- |
| 2026-06-23 | 硬盘分区 & 格式化 ext4                         | ✅    |
| 2026-06-23 | 设置开机自动挂载                               | ✅    |
| 2026-06-23 | Docker 数据迁移到 `/media/<用户名>/docker_data` | ✅    |
| 2026-06-23 | Gitea 数据迁移到 `/media/<用户名>/gitea_data`   | ✅    |
| 2026-06-23 | Gitea 启动验证：`Listen: http://0.0.0.0:3000`  | ✅    |

------

## 九、几条注意事项

1. **数据安全**：迁移前我确认过外置硬盘是空的（原来是 APFS 格式，已经格掉了）。
2. **软链接方案**：我选了软链接而不是改 Compose 文件，主要是方便 1Panel 面板接着管。
3. **ext4 格式**：Linux 原生格式，性能比 NTFS/FAT32 好。
4. **`noatime` 挂载参数**：减少硬盘读写次数，USB 硬盘寿命也能长点。

------

> 这份记录主要是留着自己以后查阅、排查问题用的。以后再往外接盘上迁别的应用，照着 Gitea 这套流程来就行，套路都一样。
