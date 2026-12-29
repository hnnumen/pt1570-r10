# 友华 PT1570-R10（RTL9617C 4GE）移植与云编译

面向 **Youhua PT1570-R10 4GE**（Realtek RTL9617C / Taurus，4×千兆电口，Wi-Fi 6，PON 光猫路由一体机）的 ImmortalWrt / OpenWrt 独立移植编译库。不存放上游源码，每次由 GitHub Actions 云拉取 `crysister/rtl9617c-immortalwrt`（`master`）并套用本仓库的 R10 板级配置固化，编译出 `.itb` 固件后发布到 Release。

> ⚠️ **RTL9617C 平台机型固件不通用**：PT1570-R10（4GE）与 PT1570-H10-CU / H10-CT / PT1500 系列（2.5G）网口与面板灯不同，**严禁互刷**。

## 板级移植内容（编译期固化，零开机脚本）

| 文件 | 作用 |
|---|---|
| `configs/dts/rtl9617c-pt1570-r10-4ge.dts` | R10 完整设备树，补全 Wi-Fi 2.4G / 5G 面板 LED（`LED_WLAN_5G`），覆盖上游 `target/linux/taurus/dts/` |
| `configs/youhua_pt1570_r10_4ge.config` | 唯一目标 `CONFIG_TARGET_taurus_generic_DEVICE_youhua_pt1570_r10_4ge=y` |
| `configs/common.config` | 通用固件配置（PON/ONU、PE 硬件卸载、WFO、LuCI 中文、时区/NTP 等） |
| `configs/ucode/mac80211.uc` | 默认 SSID 按机型固化为 `PT1570-R10_2.4G` / `PT1570-R10_5G`，国家码 CN |
| `configs/static/etc/config/luci` | LuCI 默认语言固化简体中文 |
| `scripts/*.sh` | 配置拼接、插件拉取、时区/5G 默认值、defconfig 校验、历史 Release 标记 |

面板网口灯不固化 `/etc/config/system`，遵循 OpenWrt 标准机制由首次开机的 `config_generate → board.d/01_leds` 按 `board_name` 自动生成 netdev trigger；时区/NTP 则在编译期固化进 `config_generate`，不影响 LED 生成。

## 在线编译

1. 打开本仓库 **Actions → Build 友华 PT1570-R10 (RTL9617C 4GE) → Run workflow**
   - `ignore_cache`：默认 `false`（复用工具链 / `dl` / `build_dir` 缓存加速），`true` 强制全量重编
   - `upload_release`：默认 `true`，发布到 Release
2. 也可修改 `configs/`、`scripts/` 或工作流后 push 到 `main` 自动触发；每周日 18:00 UTC 定时重编一次。
3. 产物：
   - `*-squashfs-sysupgrade.itb`：正式系统镜像
   - `*-initramfs-recovery.itb`：恢复 / 首次救砖镜像
   - `sha256sums`：校验清单（文件名带 `(Shanghai)` 编译时间戳）

缓存策略：`staging_dir/host*`、`staging_dir/tool*`、`.ccache`、`dl`、`build_dir` 均按「上游 commit + R10 profile + 配置哈希」做 key，命中缓存后单次编译约 10–20 分钟。

## 刷机与校准提醒

- **先备份再动手**：完整备份原厂 `mtd` 分区，尤其是 `mtd4(ubi_device)` 内的 `factory` 卷——内含 MAC / PON SN / Wi-Fi / BOSA 校准数据。PT1570-R10 的 `rtl9617c-factory` 工具尚不支持重建，一旦清空难以恢复；尽量避免在 U-Boot Web 页点「重建 UBI」。
- 从原厂系统迁移需配合 `rtl9617c-migration-tools`（含 `youhua-pt1570-r10-cu-4ge` 配置与 5.10 / 6.18 内核模块）及 `rtl9617c-uboot`（带 Web 恢复页）。
- 首次部署建议先用 `*-initramfs-recovery.itb` 通过恢复环境启动，确认网口、Wi-Fi、PON 正常后再刷 `sysupgrade.itb`。
- 刷机有变砖风险，一切后果由使用者自行承担。

## 致谢与许可

上游源码来自 [crysister/rtl9617c-immortalwrt](https://github.com/crysister/rtl9617c-immortalwrt) 及 ImmortalWrt / OpenWrt 社区，遵循 GPL-2.0-only 及各自组件许可证；本仓库板级 DTS / 配置与脚本同为 GPL-2.0-only。
