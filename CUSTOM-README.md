# 京东云雅典娜 AX6600 自用固件定制包

基于主流社区 Fork [`ones20250/Openwrt-AX6600`](https://github.com/ones20250/Openwrt-AX6600)（ImmortalWrt / `qualcommax/ipq60xx` / Linux 6.18 / PPE 硬件加速），参考现机 `192.168.3.254`（`jdcloud,re-cs-02`，root/password）的插件与无线配置定制。

> 本目录是**补丁包**，不是完整 OpenWrt 源码。按下面步骤覆盖到你自己的 Fork 仓库后，用 GitHub Actions 云编译出固件。本机无 Linux/WSL 编译环境，因此不在本地产出 `.bin`。

---

## 1. 现机基线（已实际读取）

| 项目 | 值 |
| --- | --- |
| 型号 | JDCloud AX6600 / `jdcloud,re-cs-02` |
| 系统 | HWRT 24.10.5，内核 6.18.38，target `qualcommax/ipq60xx` |
| 已装包 | 480 个，完整清单见 `baseline/router_packages.txt` |
| 无线 | `wlan0` 5GHz ch149/HE80/24dBm；`wlan1` 2.4GHz ch6/HE20/27dBm；`wlan2` 5GHz ch36/HE160/27dBm；SSID `kam`；WPA2/CCMP；国家 CN |
| 主要插件 | Docker/Dockerman、OpenClash、PassWall、mosdns、turboacc(NSS)、athena-led、bandix、dpanel、homebox、mini-diskmanager、oaf、ttyd、UPnP、Argon 主题、中文语言包 |

按你的确认，**插件以主流社区 Fork 现状为准**，不强行 1:1 复刻 HWRT 私有应用。差异说明见 `docs/插件对照表.md`。

---

## 2. 使用方法

### 2.1 建仓

1. 打开 <https://github.com/ones20250/Openwrt-AX6600>，点 **Fork** 到你自己的账号。
2. 把本目录的以下内容复制/覆盖到 Fork 仓库根目录：
   - `Config/GENERAL_AX6600.txt`
   - `Config/GENERAL_AX6600_PLUS.txt`
   - `Scripts/Packages.sh`
   - `Scripts/Settings.sh`（上游原版，保持即可）
   - `files/`（整个目录；或直接把 `files/etc/uci-defaults/99-athena-wifi` 放进源码 `package/base-files/files/etc/uci-defaults/`）
   - `.github/workflows/QCA-ALL.yml`（可选，已改成只编译 PLUS 版）

   仓库原有的 `Config/IPQ60XX-WIFI-YES.txt`、`WRT-CORE.yml` 等**不要删**。

3. 修改 `.github/workflows/QCA-ALL.yml` 中的默认值（或直接替换为本包提供的版本）：
   - `WRT_IP: 192.168.3.254`
   - `WRT_WORD`：改成你自己的 WiFi 密码（当前是占位符 `12345678`）
   - `WRT_NAME: Athena6600`

### 2.2 先验证配置（强烈建议）

- Actions → `QCA-ALL` → Run workflow
- 勾选 `TEST=true`，`PACKAGE` 留空
- 运行结束后查看日志中生成的 `.config`，确认没有 `Package ... is missing` 之类的致命依赖错误。

### 2.3 正式编译

- 再次 Run workflow，`TEST` 不勾选。
- PLUS 版固件约 160MB，编译约 1~2 小时。
- 完成后在 Releases 下载文件名含 `plus` 和 `jdcloud_re-cs-02` 的：
  - 从原厂/HWRT 首次刷入 → `factory.bin`
  - 已是 OpenWrt/ImmortalWrt 且分区足够 → `sysupgrade.bin`

### 2.4 刷机前必须做

1. LuCI → 系统 → 备份/升级 → **下载配置备份**。
2. 确认 `rootfs` 分区 **> 200MB**（原厂 60MB 分区不能刷 PLUS 版）。
3. Docker 数据若在 overlay 内，先完整导出到电脑；建议用分区扩容把 eMMC 挂成独立分区后再让 Docker 使用。
4. 准备不死 U-Boot 与原厂备份，断电风险自负。

### 2.5 刷机后核对

```sh
ubus call system board
iwinfo
opkg list-installed | wc -l
```

- 三个 WiFi 都出现且能连上；若 radio 顺序与文档不同，以 `iwinfo` 实际频段为准交换信道配置。
- 立即修改 WiFi 密码与 root 密码。
- OpenClash 与 PassWall2 只启用一个。

---

## 3. 目录说明

| 路径 | 作用 |
| --- | --- |
| `Config/GENERAL_AX6600.txt` | 通用包配置：社区基线 + 现机插件 |
| `Config/GENERAL_AX6600_PLUS.txt` | PLUS 版增量配置：Docker/代理/AdGuard/DDNS 等 |
| `Config/GENERAL_AX6600_UPSTREAM.txt` | 社区原版备份，便于回滚对照 |
| `Scripts/Packages.sh` | 外部插件克隆脚本（新增 mosdns/bandix/oaf/diskmanager/athena-led 等） |
| `Scripts/Settings.sh` | 社区原版，处理默认 IP/主机名/WiFi 模板 |
| `files/etc/uci-defaults/99-athena-wifi` | 首次启动写入三频优化参数 |
| `files/etc/config/wireless` | 优化参数的可读参考副本 |
| `docs/插件对照表.md` | 现机插件 → 构建配置映射与差异 |
| `docs/无线优化说明.md` | 信道/带宽/功率调整依据与回退方法 |
| `baseline/router_packages.txt` | 现机 480 个已安装包完整清单 |

---

## 4. 风险与限制

- 本包未在云端实际编译（当前环境无 GitHub 凭据/WSL），请先 `TEST=true` 验证。
- 社区 Fork 已从闭源 NSS 迁移到 PPE，`luci-app-turboacc`、`kmod-qca-nss-*` 不再选入；这是架构替换，不是漏配。
- `luci-app-dpanel`、`luci-app-store`、`luci-app-istoreenhance`、`luci-app-unishare` 等 iStore/HWRT 私有应用无稳定公开源，未纳入固件；需要的话可在刷机后用 opkg/ipk 单独装。
- 刷机有风险，务必备份并准备救砖环境。
