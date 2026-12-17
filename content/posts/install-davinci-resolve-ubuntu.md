---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: 'Ubuntu 安装 DaVinci Resolve（达芬奇）'
tags: ['Linux', 'Ubuntu', '达芬奇', 'DaVinci Resolve', '视频编辑']
categories: ['Linux']
---

## 安装显卡驱动

Ubuntu 24.04 对 `NVIDIA` 有相关支持，可以从 `软件和更新` - `附加驱动` 中安装

显卡是 4060

```bash
ubuntu-drivers devices

nvidia-smi
```

安装 CUDA

```bash
sudo apt-get install nvidia-cuda-toolkit
# 检查是否安装成功
nvcc -V
```

## 正式安装达芬奇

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

### 新建一个文件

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

运行一下

######################################################################################

以下不是必须的

## Nvidia 的设置

在我们的例子中，我们用一张 Nvidia 显卡来加速，因为所用的是支持 GPU 加速的 Studio 版本，相当引人注目，因此需要安装专有的 Nvidia 驱动程序和 CUDA 库。

首先安装 Nvidia 驱动程序

```shell
sudo apt update
sudo apt instal nvidia-driver-550
```

最好在这之后重启，并通过执行命令检查一切是否正常

英伟达-SMI

接下来使用以下命令在您的发行版上安装 Nvidia CUDA Toolkit 依赖项

```shell
sudo apt install nvidia-cuda-toolkit
```

如果您使用 AMD 或 Intel 显卡，请查找有关如何在 Intel 中管理 mRoc 加速或类似的信息。

有了这些，我们应该已经具备所需的环境了。
