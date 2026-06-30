+++
title = "Opt目录迁移至外置硬盘全记录"
date = 2026-06-30T19:20:14+08:00
draft = false
tags = ["玩客云","Armbian","1Panel","Docker"]
+++

# 玩客云 1Panel `/opt` 目录迁移至外置硬盘全记录

> 适用场景：系统盘空间不足（如玩客云内置存储仅 6.9GB），需将 `/opt` 目录（含 1Panel 及 Docker 应用数据）迁移到大容量外置硬盘，并通过软链接实现无缝访问。

------

## 1. 背景与目标

- **设备**：玩客云（Arm 架构）
- **系统盘**：`/dev/mmcblk1p2`，容量 **6.9GB**，使用率高达 **72%**，剩余不足 2GB。
- **外置硬盘**：`/dev/sda1`，容量 **458GB**，挂载于 `/media/laosong`，剩余 440GB+。
- **目标**：将 `/opt` 目录完整迁移到外置硬盘，释放系统盘空间，保证 1Panel 及所有容器（如 Komga）正常运行。

------

## 2. 迁移方案选择

采用 **复制 → 重命名原目录 → 创建软链接** 的方式，优点：

- 可随时回滚（保留原目录备份）。
- 对现有服务透明，无需修改配置。

------

## 3. 操作步骤

### 3.1 停止 1Panel 服务和 Docker 容器

bash

```
# 停止 1Panel（使用内置管理命令）
sudo 1pctl stop

# 停止所有 Docker 容器
docker stop $(docker ps -q)
```



### 3.2 复制 `/opt` 到外置硬盘

bash

```
# 使用 cp -a 保留权限与属性
sudo cp -a /opt /media/laosong/opt

# 或使用 rsync（支持断点续传，推荐）
sudo rsync -av /opt/ /media/laosong/opt/
```



### 3.3 验证复制完整性

bash

```
sudo du -sh /opt /media/laosong/opt
```



输出示例（大小应接近）：

text

```
530M    /opt
542M    /media/laosong/opt
```



### 3.4 重命名原目录（作为备份）

bash

```
sudo mv /opt /opt.bak
```



### 3.5 创建软链接

bash

```
sudo ln -s /media/laosong/opt /opt
```



### 3.6 验证软链接

bash

```
ls -ld /opt
```



预期输出：

text

```
lrwxrwxrwx 1 root root 18 Jun 30 03:05 /opt -> /media/laosong/opt
```



### 3.7 启动服务

bash

```
# 启动 1Panel
sudo 1pctl start

# 启动所有容器
docker start $(docker ps -aq)
```



### 3.8 删除备份（确认服务正常后执行）

bash

```
sudo rm -rf /opt.bak
```



------

## 4. 迁移效果验证

### 4.1 系统盘空间变化

| 时间点 | 已用  | 可用  | 使用率 |
| :----- | :---- | :---- | :----- |
| 迁移前 | 4.9GB | 2.0GB | 72%    |
| 迁移后 | 4.3GB | 2.5GB | 64%    |

释放约 **600MB** 空间，使用率下降 **8%**。

### 4.2 系统整体负载

- CPU 负载从 56% 降至 2%
- 内存使用率从 71% 降至 65%
- 运行状态：流畅

（验证命令：`df -h /`，`htop` 等）

------

## 5. 后续维护与注意事项

### 5.1 开机自动挂载外置硬盘

**必须配置**，否则系统重启后 `/media/laosong` 丢失，软链接失效。

bash

```
# 查看文件系统类型
blkid /dev/sda1   # 记录 TYPE 字段，如 ext4

# 添加到 /etc/fstab（假设为 ext4）
echo '/dev/sda1 /media/laosong ext4 defaults 0 0' | sudo tee -a /etc/fstab

# 测试挂载
sudo mount -a
```



### 5.2 定期清理日志与 Docker 缓存

bash

```
# 清理 Docker 无用镜像、容器、网络、构建缓存
docker system prune -a -f

# 限制系统日志大小（保留 100MB）
sudo journalctl --vacuum-size=100M
```



### 5.3 回滚方案（万一异常）

bash

```
sudo rm -f /opt                # 删除软链接
sudo mv /opt.bak /opt          # 恢复原目录
sudo 1pctl start
docker start $(docker ps -aq)
```



------

## 6. 总结

- ✅ `/opt` 目录已成功迁移至外置硬盘，并通过软链接无缝衔接。
- ✅ 系统盘使用率从 72% 降至 64%，可用空间增加，系统运行更流畅。
- ✅ 所有 1Panel 及 Docker 服务正常运行，数据完整。
- ✅ 配置了开机自动挂载，确保重启无忧。

本次迁移为小存储设备（如玩客云）提供了可复制的扩容方案，有效延长设备使用寿命。