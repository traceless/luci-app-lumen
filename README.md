# luci-app-lumen

Lumen 是 LuCI 的轻量级边缘网关插件，纯 C 实现的 `lumend` 守护进程 + LuCI 前端，
提供 DDNS、SSL 证书（ACME v2 自动续期）、反向代理、端口转发、服务与备份管理。

本仓库是它在 ImmortalWrt 25.12 / OpenWrt 25.12 上的独立打包版本，以 feed 形式引入，
不依赖任何特定机型。

## 来源

移植自 [fxfall/ZWRT](https://github.com/fxfall/ZWRT) 的 `package/fxfall/luci-app-lumen`
（v1.2.1-r6，MIT 许可）。上游代码未做修改，仅重新组织为独立 feed 仓库。

## 命名

`Lumen` 是拉丁语「光」，也是光通量单位（流明，lm），解剖学中还指「管腔、通道」。
插件的作用正是把外部的域名/证书/HTTPS 引到内网，因此菜单显示为 **Lumen 流明**：
保留英文名便于对照上游，加上中文含义便于识别。包名、配置路径与服务名仍为 `lumen`。

原项目面向中兴 ZX279133/ZX279132 平台；本包只使用 fw4 的
`/usr/share/nftables.d/chain-pre/{input,forward}` 注入机制与标准 OpenWrt 接口，
因此可运行在其它已支持该机制的 ImmortalWrt 25.12 设备上（如 MT7981/MT7986）。

## 依赖

`luci-base`、`rpcd`、`ucode`（fs/uci/ubus 模块）、`libopenssl`、`libuci`、
`libjson-c`、`nftables-json`、`ca-bundle`。无额外内核模块。

## 构建

```bash
# 固件源码树根目录
echo 'src-git lumen https://github.com/traceless/luci-app-lumen.git;main' >> feeds.conf.default
./scripts/feeds update lumen
./scripts/feeds install luci-app-lumen
make menuconfig     # LuCI -> Applications -> luci-app-lumen
make package/feeds/lumen/luci-app-lumen/compile V=s
```

产物位于 `bin/packages/<arch>/lumen/luci-app-lumen_<version>_<arch>.apk`（apk）或 `.ipk`（opkg）。

本地调试时可用 `src-link lumen /path/to/luci-app-lumen` 代替 `src-git`，免去推送。

## 注意

- `fw4` 需支持 `chain-pre` 自动注入（OpenWrt 23.05 以后默认支持）。不支持时端口转发与
  反向代理的 nft 规则不会生效。
- 服务默认监听 80/443 之外由 `lumend` 自行管理的端口组合，启用前请确认与 `uhttpd`
  不冲突，相关端口在「系统」页可改。
- 升级保留 `/etc/config/lumen` 与 `/etc/lumen/`（见 `lib/upgrade/keep.d/lumen`）。

## 许可

MIT，见 [LICENSE](LICENSE)。
