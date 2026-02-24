---
title: 磁盘管理
description: 
published: true
date: 2025-05-31T06:09:53.125Z
tags: 
editor: markdown
dateCreated: 2025-05-31T06:09:44.652Z
---

# 磁盘管理
## 查询已经安装的磁盘

通过：`fdisk -lu`

```shell
root@Ali:/# fdisk -lu
Disk /dev/vda: 40 GiB, 42949672960 bytes, 83886080 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 8697D9E1-358B-4689-BFA2-61E5DF607893

Device      Start      End  Sectors  Size Type
/dev/vda1    2048     4095     2048    1M BIOS boot
/dev/vda2    4096   395263   391168  191M EFI System
/dev/vda3  395264 83886046 83490783 39.8G Linux filesystem


Disk /dev/vdb: 20 GiB, 21474836480 bytes, 41943040 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x03be7a69

Device     Boot Start      End  Sectors Size Id Type
/dev/vdb1        2048 41943039 41940992  20G 83 Linux
```

## 挂载数据盘

```shell
mount /dev/vdb1 /mnt
```

## 查询挂载结果

通过`df -Th`

```shell
root@Ali:/# df -Th
Filesystem     Type      Size  Used Avail Use% Mounted on
udev           devtmpfs  820M     0  820M   0% /dev
tmpfs          tmpfs     168M  620K  168M   1% /run
/dev/vda3      ext4       40G  3.3G   34G   9% /
tmpfs          tmpfs     839M     0  839M   0% /dev/shm
tmpfs          tmpfs     5.0M     0  5.0M   0% /run/lock
/dev/vda2      vfat      189M   12M  177M   7% /boot/efi
tmpfs          tmpfs     168M     0  168M   0% /run/user/0
/dev/vdb1      ext4       20G   24K   19G   1% /mnt
```