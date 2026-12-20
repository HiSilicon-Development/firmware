# HiSilicon-Development 线刷包发布站

[全量线刷包（`debian-13.8-6.18.70-20261221`）](https://github.com/HiSilicon-Development/firmware/releases/tag/debian-13.8-6.18.70-20261221) · [官方签名 APT 仓库（内核更新 / 头文件 / 组件）](https://github.com/HiSilicon-Development/repo)

本仓库仅发布各机型**全量线刷包**（[Releases](https://github.com/HiSilicon-Development/firmware/releases)）。内核更新包与 `linux-headers` 均已统一迁移至官方签名 APT 仓库 [`HiSilicon-Development/repo`](https://github.com/HiSilicon-Development/repo)。

## 当前支持平台（Debian 13.8 / Linux 6.18.70）

| 平台 SoC | 支持机型 | 全量线刷包 | APT 内核更新包 |
| --- | --- | --- | --- |
| **Hi3798CV200** | 歌华 DVB-IP1001 / 1002 / 1004（MxL214 & R858） / 1006 | HiTool（带硬件 ID 生成工具） | `dvbip-kernel-100*` |
| **Hi3798MV310** | 烽火 HG680-KA / HG680-KB | HiTool（带 `hg680ka-idgen.exe`） | `histb-kernel-hg680k*` |
| **GK6323V100C** | 中移 CM311-5S-ZG | HiTool（带 `cm311-5s-idgen.exe`） | `linux-kernel-cm311-5s` |
| **MStar MSO9385** | 中移 CM311-3 | 暂未附带 `MstarUpgrade_ANP.bin` 全量包 | `linux-kernel-cm311-3` |

## 更新日志

### 2026-12-21（`debian-13.8-6.18.70-20261221`）

- **全量线刷包**：发布 Debian 13.8 + Linux `6.18.70` 全量线刷包（`DVBIP-1001` / `1002` / `1004` 双高频头 / `1006` / `HG680-KA` / `HG680-KB` / `CM311-5S-ZG`），均预置官方签名 APT 源 [`HiSilicon-Development/repo`](https://github.com/HiSilicon-Development/repo) 并修正各机型默认主机名。
- **发布职责拆分**：本仓库仅保留全量线刷包；在线内核更新与 `linux-headers-6.18.70-*_arm64.deb` 全部统一通过 [`HiSilicon-Development/repo`](https://github.com/HiSilicon-Development/repo) 分发与升级。
- **DVBIP\* 组件与隔离**：`dvbip-panel` 更新为模块化 ARM64 Cython 双 ABI 二进制包（兼容 Debian 12 Python 3.11 / Debian 13 Python 3.13）；`dvbip-kodi22` 更新 GBM 二进制及 4 个内置插件与 `repository.dvbip`；`dvbip-firmware` 不含 SuperDVB 固件；所有 `dvbip-*` 仅限歌华 `DVBIP-1001 / 1002 / 1004 / 1006` 安装。
- **非 DVBIP\* 机型**：`HG680-KA / HG680-KB / CM311-5S-ZG` 线刷包不含任何 `dvbip-*` 与 DVB 固件；`HG680-KA` 内置 MT7668 Wi-Fi/BT 固件。
- **CM311-3 说明**：本版暂未附带 `MstarUpgrade_ANP.bin` 全量包；已刷机系统请通过 [`HiSilicon-Development/repo`](https://github.com/HiSilicon-Development/repo) 安装/更新 `linux-kernel-cm311-3` 与 `linux-headers-6.18.70-cm311-3`。

## 说明

- 发布对应开源源码：内核 [`linux-6.18.y`](https://github.com/HiSilicon-Development/linux-6.18.y) @ `80ada73d9d57`、开源 EL3 [`trusted-firmware-a`](https://github.com/HiSilicon-Development/trusted-firmware-a) @ `60bbf104e6`、构建脚本 [`build`](https://github.com/HiSilicon-Development/build) @ `9d27eff` / [`manifest`](https://github.com/HiSilicon-Development/manifest) @ `32317f9`、管理面板 [`dvbip-panel`](https://github.com/HiSilicon-Development/dvbip-panel) @ `c382851`。GitHub 自动生成的本仓库源码压缩包不是内核对应源码。
- 全量刷机包中的原厂引导组件与非开源固件许可独立；设备身份数据（MAC/SN）绝不随包分发。
