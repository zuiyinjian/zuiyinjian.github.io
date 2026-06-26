---
date: '2026-06-26T15:41:26+08:00'
draft: false
title: 'Ubuntu 安装 DaVinci Resolve（达芬奇）'
tags: ['Linux', 'Ubuntu', '达芬奇', 'DaVinci Resolve', '视频编辑']
categories: ['Linux']
---

### 安装显卡驱动

Ubuntu24.04对 `NVIDIA` 有相关支持，可以从 `软件和更新` - `附加驱动` 中安装

显卡是4060

```bash
ubuntu-drivers devices


nvidia-smi

```



安装 cuda

```bash
sudo apt-get install nvidia-cuda-toolkit
#检查是否安装成功
nvcc -V
```

### 正式安装达芬奇

```bash
#解压
unzip DaVinci_Resolve_Studio_18.6.6_Linux.zip
#安装依赖项
sudo apt update
sudo apt install -y libfuse2

./DaVinci_Resolve_18.6.6_Linux.run --appimage-extract

cd squashfs-root
#排除掉这几个依赖
sed -i '/libapr1/d; /libaprutil1/d; /libasound2/d; /libglib2.0-0/d' ./AppRun
#安装这几个依赖
sudo apt update
sudo apt install -y libapr1 libaprutil1 libasound2t64  libglib2.0-0 libxcb-cursor0

#安装达芬奇
sudo ./AppRun -i 
# 两个确认 y y


```

#### 新建一个文件

```bash
#随便起个名字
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

在我们的例子中，我们有一张 Nvidia 卡来加速版本，因为我们有支持 GPU 加速的 Studio 版本，这是相当引人注目的，所以我们必须安装专有的 Nvidia 驱动程序和 Cuda 库。

我们将从安装 Nvidia 驱动程序开始

```shell
sudo apt update
sudo apt instal nvidia-driver-550
```

最好在此之后重新启动并通过执行命令检查一切是否正确

英伟达-SMI

接下来是使用以下命令在您的发行版上安装 Nvidia Cuda Toolkit 依赖项

```shell
sudo apt install nvidia-cuda-toolkit
```

如果您有 AMD 或 Intel 显卡，您应该查找有关如何在 Intel 中管理 mRoc 加速或类似信息的信息。

有了这个，我们应该已经拥有了能够拥有环境所必需的东西