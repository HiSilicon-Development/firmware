# HiSilicon-Development 固件与内核更新发布站

[所有下载与更新记录（Releases）](https://github.com/HiSilicon-Development/firmware/releases) · [扩展组件（FFmpeg 9.1 / OSCam）](https://github.com/HiSilicon-Development/extra)

本仓库 Git 分支仅保留说明文档，所有**全量刷机包**与**在线内核更新包**均发布于 [Releases](https://github.com/HiSilicon-Development/firmware/releases)。

## 当前支持平台（Linux 6.18.67 / Debian 13.8）

| 平台 SoC | 支持机型 | 全量刷机方式 | 在线内核更新 |
| --- | --- | --- | --- |
| **Hi3798CV200** | 歌华 DVB-IP1001 / 1002 / 1004（MxL214 & R858） / 1006 | HiTool（带硬件 ID 生成工具） | `update-100*.tar.gz` |
| **Hi3798MV310** | 烽火 HG680-KA / HG680-KB | HiTool（带 `hg680ka-idgen.exe`） | `update-hg680k*.tar.gz` |
| **GK6323V100C** | 中移 CM311-5S-ZG | HiTool（带 `cm311-5s-idgen.exe`） | `update-cm311-5s-*.tar.gz` |
| **MStar MSO9385** | 中移 CM311-3 | U 盘 `MstarUpgrade_ANP.bin` | `update-cm311-3-*.tar.gz` |

## 说明

- 发布对应开源源码：内核 [`linux-6.18.y`](https://github.com/HiSilicon-Development/linux-6.18.y) @ `9a3ab8951c83`、开源 EL3 [`trusted-firmware-a`](https://github.com/HiSilicon-Development/trusted-firmware-a) @ `60bbf104e6`、构建脚本 [`build`](https://github.com/HiSilicon-Development/build) @ `6de4d1e`。GitHub 自动生成的本仓库源码压缩包不是内核对应源码。
- 在线内核更新包仅用于匹配的 Linux 分区布局；从 6.12.y 升级至 6.18.y 并重启进入新内核后，可运行 `sudo ./update-<板型>/update.sh --cleanup-obsolete` 清理已内置进内核的旧 VDEC 固件残留。
- 全量刷机包中的原厂引导组件与非开源固件许可独立；设备身份数据（MAC/SN）绝不随包分发。
