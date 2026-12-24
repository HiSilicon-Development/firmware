# HiSilicon-Development 线刷包发布站

[下载最新线刷包（Releases）](https://github.com/HiSilicon-Development/firmware/releases/latest) · [日常在线升级（APT 软件源）](https://github.com/HiSilicon-Development/repo)

本仓库**仅用于存放各机型的首次完整线刷包**；版本更新说明写在对应的 Release 页面中。已安装系统请通过 [`HiSilicon-Development/repo`](https://github.com/HiSilicon-Development/repo) 执行 `sudo apt update && sudo apt upgrade` 无损升级。

> **⚠️ 清数据提醒**：这里的所有完整线刷包（**包括 CM311-3 的 U 盘刷机包 `MstarUpgrade_ANP.bin`**）都会重新分区并清空原有系统数据，刷机前请务必备份个人文件。已安装系统请直接通过 [`HiSilicon-Development/repo`](https://github.com/HiSilicon-Development/repo) 执行 `sudo apt update && sudo apt upgrade` 无损升级。

## 支持机型与刷机方式

| 平台 SoC | 支持机型 | 首次刷机方式 |
| --- | --- | --- |
| **Hi3798CV200** | 歌华 DVB-IP1001 / 1002 / 1004（MxL214 & R858） / 1006 | HiTool 线刷（带硬件 ID 生成工具） |
| **Hi3798MV310** | 烽火 HG680-KA / HG680-KB | HiTool 线刷（带 `hg680ka-idgen.exe`） |
| **GK6323V100C** | 中移 CM311-5S-ZG | HiTool 线刷（带 `cm311-5s-idgen.exe`） |
| **MStar MSO9385** | 中移 CM311-3 | U 盘自动刷机（`MstarUpgrade_ANP.bin`） |

## 刷机注意事项

- **HiTool 线刷**：关闭“启动自动更新 bootargs 中分区表信息”，并保持 `deviceinfo` / `hwconfig` 分区**不勾选**，以保留原厂 MAC 与序列号。
- **CM311-3**：解压出 `MstarUpgrade_ANP.bin` 放至 FAT32 U 盘根目录进行免拆自动刷机（会清空原有系统数据，保留原厂 `MBOOT` / `MPOOL` 与 MAC/SN）。
- 所有完整线刷包均已预置官方软件源，开机即可通过 `apt` 在线更新；设备身份数据（MAC/SN）绝不随包分发。

## 已装系统在线热更新（免重新线刷）

已经刷入本组织 Debian 12 / 13 系统的设备，后续更新**无需再下载本仓库的完整线刷包或 U 盘包**，直接通过官方 APT 软件源在线热更新，保留全部用户数据与配置：

```bash
sudo apt update && sudo apt upgrade
sudo reboot
```

- **首次接入软件源 / 核对各机型内核包名**：请查看 [`HiSilicon-Development/repo`](https://github.com/HiSilicon-Development/repo)。
- **每次热更新内容说明**：请查看 [`repo` Releases](https://github.com/HiSilicon-Development/repo/releases)。
- **安全与回滚**：内核更新前会自动校验设备型号与分区容量并备份上一版内核至 `/var/backups/dvbip-kernel/prev/`，写入后执行 SHA-256 回读校验；异常时歌华设备可执行 `sudo dvbip-rollback && sudo reboot` 一键回滚。

## 对应开源源码

- 内核：[`linux-6.18.y`](https://github.com/HiSilicon-Development/linux-6.18.y)（`6.18.y` 分支）
- 开源引导固件（TF-A）：[`trusted-firmware-a`](https://github.com/HiSilicon-Development/trusted-firmware-a)
- 构建脚本与清单：[`build`](https://github.com/HiSilicon-Development/build) · [`manifest`](https://github.com/HiSilicon-Development/manifest)

> 注：Release 页面自带的 `Source code (zip/tar.gz)` 仅包含本仓库的 `README.md` 说明文档，内核与构建源码请从上方链接下载。

## 说明

- 全量刷机包中的原厂引导组件与非开源固件许可独立。
- 各版本更新说明请直接查看对应 [Release 页面](https://github.com/HiSilicon-Development/firmware/releases)。
