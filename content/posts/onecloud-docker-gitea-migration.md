---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: '玩客云 Docker 及 Gitea 数据迁移到外置硬盘完整记录'
slug: onecloud-docker-gitea-migration
tags: ['玩客云', 'Docker', 'Gitea', '数据迁移', 'OneCloud']
categories: ['玩客云']
---

## 一、环境信息

| 项目           | 详情              |
| :------------- | :---------------- |
| 设备           | 玩客云 (OneCloud) |
| 操作系统       | Armbian / Debian  |
| 外置硬盘挂载点 | `/media/laosong`  |
| 硬盘格式       | ext4              |
| 面板工具       | 1Panel            |
| 迁移日期       | 2026-06-23        |

------

## 二、迁移前磁盘状态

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
/dev/sda1: UUID="43823741-6590-4f7d-b1e4-527a3c7019e2" BLOCK_SIZE="4096" TYPE="ext4" PARTUUID="43955ec2-925c-8344-8fd3-255c24e86c15"
```

------

## 三、硬盘格式化与开机自动挂载

### 3.1 重新分区（清除旧分区表）

```bash
sudo fdisk /dev/sda
```

交互操作步骤：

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

### 3.2 格式化为 ext4

```bash
sudo mkfs.ext4 /dev/sda1
```

### 3.3 创建挂载目录并手动挂载

```bash
sudo mkdir -p /media/laosong
sudo mount /dev/sda1 /media/laosong
df -h /media/laosong   # 验证挂载
```

### 3.4 获取 UUID 并设置开机自动挂载

```bash
sudo blkid /dev/sda1
# 输出: UUID="43823741-6590-4f7d-b1e4-527a3c7019e2" ...
```

编辑 `/etc/fstab`：

```bash
sudo nano /etc/fstab
```

添加以下内容到文件末尾：

```
UUID=43823741-6590-4f7d-b1e4-527a3c7019e2  /media/laosong  ext4  defaults,noatime  0  2
```

验证配置：

```bash
sudo mount -a   # 无报错则配置正确
```

### 3.5 设置目录权限

```bash
sudo chmod 777 /media/laosong
```

------

## 四、Docker 数据迁移到外置硬盘

### 4.1 创建新的 Docker 数据目录

```bash
sudo mkdir -p /media/laosong/docker_data
```

### 4.2 停止 Docker 服务

```bash
sudo systemctl stop docker.socket
sudo systemctl stop docker
sudo systemctl stop containerd
```

### 4.3 迁移 Docker 数据

```bash
sudo rsync -avP /var/lib/docker/ /media/laosong/docker_data/
```

### 4.4 修改 Docker 配置

```bash
sudo nano /etc/docker/daemon.json
```

写入以下内容：

```json
{
  "data-root": "/media/laosong/docker_data"
}
```

> 如果已有其他配置（如镜像加速器），在 `{}` 内追加 `"data-root": "/media/laosong/docker_data"`，注意用逗号分隔。

### 4.5 启动 Docker 并验证

```bash
sudo systemctl start docker
docker info | grep "Docker Root Dir"
# 预期输出: Docker Root Dir: /media/laosong/docker_data

docker ps -a   # 检查所有容器状态
```

### 4.6 清理旧数据（确认无误后执行）

```bash
sudo rm -rf /var/lib/docker
```

------

## 五、Gitea 数据迁移到外置硬盘

### 5.1 环境信息

| 项目       | 详情                                |
| :--------- | :---------------------------------- |
| 容器名     | `1Panel-gitea-7cy3`                 |
| 原数据目录 | `/opt/1panel/apps/gitea/gitea/data` |
| 新数据目录 | `/media/laosong/gitea_data`         |

### 5.2 创建新目录

```bash
sudo mkdir -p /media/laosong/gitea_data
```

### 5.3 停止 Gitea 容器

```bash
docker stop 1Panel-gitea-7cy3
```

### 5.4 迁移数据

```bash
sudo rsync -avP /opt/1panel/apps/gitea/gitea/data/ /media/laosong/gitea_data/
```

### 5.5 备份旧目录并创建软链接

```bash
sudo mv /opt/1panel/apps/gitea/gitea/data /opt/1panel/apps/gitea/gitea/data.bak
sudo ln -s /media/laosong/gitea_data /opt/1panel/apps/gitea/gitea/data
```

### 5.6 启动容器并验证

```bash
docker start 1Panel-gitea-7cy3
docker logs 1Panel-gitea-7cy3 --tail 30
```

验证软链接：

```bash
ls -l /opt/1panel/apps/gitea/gitea/data
# 应显示: lrwxrwxrwx ... /media/laosong/gitea_data
```

验证网页访问：

```
http://192.168.0.151:3000
```

### 5.7 清理旧数据（确认无误后执行）

```bash
sudo rm -rf /opt/1panel/apps/gitea/gitea/data.bak
```

------

## 六、最终验证清单

| 检查项           | 验证命令                                  | 预期结果                         |
| :--------------- | :---------------------------------------- | :------------------------------- |
| 硬盘挂载         | `df -h /media/laosong`                    | 显示磁盘容量                     |
| 开机自动挂载     | `cat /etc/fstab | grep laosong`           | 显示 UUID 配置                   |
| Docker 根目录    | `docker info | grep "Docker Root Dir"`    | `/media/laosong/docker_data`     |
| Docker 容器状态  | `docker ps -a`                            | 容器正常运行                     |
| Gitea 数据软链接 | `ls -l /opt/1panel/apps/gitea/gitea/data` | 指向 `/media/laosong/gitea_data` |
| Gitea 网页访问   | 浏览器访问 `http://IP:3000`               | 页面正常加载                     |

------

## 七、应急回滚方案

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

## 八、操作记录摘要

| 时间       | 操作                                           | 状态 |
| :--------- | :--------------------------------------------- | :--- |
| 2026-06-23 | 硬盘分区 & 格式化 ext4                         | ✅    |
| 2026-06-23 | 设置开机自动挂载                               | ✅    |
| 2026-06-23 | Docker 数据迁移到 `/media/laosong/docker_data` | ✅    |
| 2026-06-23 | Gitea 数据迁移到 `/media/laosong/gitea_data`   | ✅    |
| 2026-06-23 | Gitea 启动验证：`Listen: http://0.0.0.0:3000`  | ✅    |

------

## 九、注意事项

1. **数据安全**：迁移前已确认外置硬盘数据为空（原为 APFS 格式，已格式化）。
2. **软链接方案**：采用软链接而非修改 Compose 文件，便于 1Panel 面板管理。
3. **ext4 格式**：Linux 原生格式，性能优于 NTFS/FAT32。
4. **`noatime` 挂载参数**：减少硬盘读写次数，延长 USB 硬盘寿命。

------

> 本文档供日后查阅和问题排查使用，如有新增迁移应用可参照 Gitea 流程操作。