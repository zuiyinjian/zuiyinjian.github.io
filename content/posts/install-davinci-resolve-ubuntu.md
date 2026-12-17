---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: 'Ubuntu 安装 DaVinci Resolve（达芬奇）'
tags: ['Linux', 'Ubuntu', '达芬奇', 'DaVinci Resolve', '视频编辑']
categories: ['Linux']
---

想在 Ubuntu 上剪片，达芬奇基本绕不开。我这张卡是 4060，装的时候被那一堆 AppImage 依赖折腾得够呛，干脆把跑通的步骤记下来，下次重装直接照抄😂

## 先把显卡驱动收拾利索

Ubuntu 24.04 对 `NVIDIA` 是有现成支持的，我直接从 `软件和更新` - `附加驱动` 里装就行，比命令行省心。

```bash
ubuntu-drivers devices

nvidia-smi
```

CUDA 也得跟上，顺手装了：

```bash
sudo apt-get install nvidia-cuda-toolkit
# 检查是否安装成功
nvcc -V
```

## 正式开装达芬奇

```bash
# 解压
unzip DaVinci_Resolve_Studio_18.6.6_Linux.zip
# 安装依赖项
sudo apt update
sudo apt install -y libfuse2

./DaVinci_Resolve_18.6.6_Linux.run --appimage-extract

cd squashfs-root
# 排除掉这几个依赖
sed -i '/libapr1/d; /libaprutil1/d; /libasound2/d; /libglib2.0-0/d' ./AppRun
# 安装这几个依赖
sudo apt update
sudo apt install -y libapr1 libaprutil1 libasound2t64  libglib2.0-0 libxcb-cursor0

# 安装达芬奇
sudo ./AppRun -i 
# 两个确认 y y
```

### 顺手新建一个脚本文件

解包完还得补一堆软链接，我习惯写个小脚本一次搞定：

```bash
# 随便起个名字
vim  dafenq.sh

#!/bin/bash

# Array con los nombres de las bibliotecas
libraries=(
  "libglib-2.0.so.0"
  "libgobject-2.0.so.0"
  "libgstreamer-1.0.so.0"
  "libgstsdp-1.0.so.0"
  "libgstwebrtc-1.0.so.0"
  "libgio-2.0.so.0"
  "libgmodule-2.0.so.0"
  "libgstrtp-1.0.so.0"
  "libgstpbutils-1.0.so.0"
  "libgstbase-1.0.so.0"
  "libgstvideo-1.0.so.0"
  "libgstaudio-1.0.so.0"
  "libgsttag-1.0.so.0"
  "liborc-0.4.so.0"
)

# Loop para crear los enlaces simbólicos
for lib in "${libraries[@]}"; do
    ln -sf "/usr/lib/x86_64-linux-gnu/$lib" /opt/resolve/libs/
done

保存
```

存好运行一下就完事。

######################################################################################

下面这块不是必须的，跳过也不影响达芬奇正常用。

## Nvidia 这边再补几刀（可选）

我用的是一张 Nvidia 显卡来加速，而且装的是支持 GPU 加速的 Studio 版本，效果确实醒目，所以专有 Nvidia 驱动和 CUDA 库都得装上，不然等于白瞎这张卡。

先把 Nvidia 驱动装上：

```shell
sudo apt update
sudo apt instal nvidia-driver-550
```

装完最好重启一下，再用 `nvidia-smi` 确认一切正常。

然后用下面的命令把 CUDA Toolkit 依赖装上：

```shell
sudo apt install nvidia-cuda-toolkit
```

要是你手里是 AMD 或 Intel 显卡，那就得另找路子了，比如 Intel 那边怎么弄 ROCm 加速之类的。

到这儿环境就算齐活了。说实话最坑的就是 `AppRun` 自带那几个老库，版本对不上根本起不来——上面那行 `sed` 就是专门把它们排除掉的，千万别手滑删了😂
