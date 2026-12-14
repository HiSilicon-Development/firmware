# HiSilicon-Development 固件与内核更新发布站

[所有下载与更新记录（Releases）](https://github.com/HiSilicon-Development/firmware/releases) · [扩展组件（FFmpeg 9.1 / OSCam / Kodi 22）](https://github.com/HiSilicon-Development/extra)

本仓库 Git 分支仅保留说明文档，所有**全量刷机包**与**在线内核更新包**均发布于 [Releases](https://github.com/HiSilicon-Development/firmware/releases)。

## 当前支持平台（Linux 6.18.67 / Debian 13.8）

| 平台 SoC | 支持机型 | 全量刷机包 | 在线内核更新与 Headers |
| --- | --- | --- | --- |
| **Hi3798CV200** | 歌华 DVB-IP1001 / 1002 / 1004（MxL214 & R858） / 1006 | [`debian-13.8-6.18.67-dvbip-20261214`](https://github.com/HiSilicon-Development/firmware/releases/tag/debian-13.8-6.18.67-dvbip-20261214)（集成 DVB-IP 控制台 + Kodi 22 + TvHeadend + OSCam + HiVXE-FFmpeg） | [`kernel-6.18.67-dvbip-20261214`](https://github.com/HiSilicon-Development/firmware/releases/tag/kernel-6.18.67-dvbip-20261214)（含纯 GCC Headers 与可选控制台） |
| **Hi3798MV310** | 烽火 HG680-KA / HG680-KB | [`debian-13.8-6.18.67`](https://github.com/HiSilicon-Development/firmware/releases/tag/debian-13.8-6.18.67)（HiTool + `hg680ka-idgen.exe`） | [`kernel-6.18.67`](https://github.com/HiSilicon-Development/firmware/releases/tag/kernel-6.18.67)（`update-hg680k*.tar.gz`） |
| **GK6323V100C** | 中移 CM311-5S-ZG | [`debian-13.8-6.18.67`](https://github.com/HiSilicon-Development/firmware/releases/tag/debian-13.8-6.18.67)（HiTool + `cm311-5s-idgen.exe`） | [`kernel-6.18.67`](https://github.com/HiSilicon-Development/firmware/releases/tag/kernel-6.18.67)（`update-cm311-5s-*.tar.gz`） |
| **MStar MSO9385** | 中移 CM311-3 | [`debian-13.8-6.18.67`](https://github.com/HiSilicon-Development/firmware/releases/tag/debian-13.8-6.18.67)（U 盘 `MstarUpgrade_ANP.bin`） | [`kernel-6.18.67`](https://github.com/HiSilicon-Development/firmware/releases/tag/kernel-6.18.67)（`update-cm311-3-*.tar.gz`） |

## 扩展组件兼容说明（[`HiSilicon-Development/extra`](https://github.com/HiSilicon-Development/extra/releases/tag/2026.12.14)）

- **HiVXE FFmpeg 9.1**（`GLIBC <= 2.35`）与 **OSCam（SCI + PCSC + libusb）**（`GLIBC <= 2.34`）完整兼容 **Debian 12（bookworm）与 Debian 13（trixie）ARM64**。
- **Kodi 22（Piers）** 独立安装包适用于 **Debian 13（trixie）ARM64**（已包含 APT `-1` 防覆盖锁定与 ALSA HDMI 直通配置）。

## 说明

- 发布对应开源源码：内核 [`linux-6.18.y`](https://github.com/HiSilicon-Development/linux-6.18.y) @ `2d64df316db7`（DVBIP-100* 2026-12-14）/ `9a3ab8951c83`（四平台 2026-12-07）、[`FFmpeg`](https://github.com/HiSilicon-Development/FFmpeg) @ `fbf8c96cd9`、开源 EL3 [`trusted-firmware-a`](https://github.com/HiSilicon-Development/trusted-firmware-a) @ `60bbf104e6`。GitHub 自动生成的本仓库源码压缩包不是内核对应源码。
- 在线内核更新包仅用于匹配的 Linux 分区布局；从 6.12.y 升级至 6.18.y 并重启进入新内核后，建议按更新脚本提示执行 `--cleanup-obsolete` 清理已内置进内核的旧 VDEC 固件。
