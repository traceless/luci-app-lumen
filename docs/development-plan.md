# Lumen 后续开发计划

本文基于与 Lucky 的功能对比（Lucky 仅 1.4.10 及以前开源，后续功能需自行重写），
按「对路由器场景的实际收益 / 实现成本 / 安全面」排序。P3 为明确不做的项，
避免后续重复讨论。

前置原则：

- 先加固、后加功能。新增功能不得扩大现有攻击面（尤其是证书私钥、nft 规则生成、
  备份恢复这三条路径）。
- 保持「单进程、无额外运行时依赖」的定位，不引入 Go/Python/Node。
- 所有新增配置项必须能通过 `uci` 校验，非法值直接拒绝，不做静默降级。

## P1（优先实现）

### 1. 证书签发后自动部署

现状：只把证书写到 `/etc/lumen/certs`，用户需手工拷贝到 uhttpd 或其它服务。

设计：

- 新增「部署目标」配置（`lumen.cert.<id>.deploy` 列表），支持：
  - `uhttpd`：写 `/etc/uhttpd.crt`、`/etc/uhttpd.key`，执行 `/etc/init.d/uhttpd reload`
  - `custom`：用户指定证书/私钥落盘路径
- 续期成功后自动重新部署；部署失败回滚到上一份文件并记录日志。
- 私钥写入使用 `0600`，临时文件用 `mkstemp` + `rename` 原子替换。

涉及：`src/acme_ddns.c`、`src/lumend.c`、`root/usr/share/rpcd/ucode/luci.lumen`、
`htdocs/.../certs.js`。

验收：签发/续期后 uhttpd 使用新证书（`openssl s_client` 校验指纹一致）；私钥权限 `600`；
部署失败时原证书仍可用。

### 2. 反向代理多后端 + 健康检查 / 故障转移

现状：一条规则只有一个 `backend_host`（`proxy.c:952` 解析单目标），后端故障即整条不可用。

设计：

- 后端改为列表，支持权重；默认轮询。
- 被动健康检查：连接失败/超时累计到阈值后进入冷却期（如 30s），冷却结束放一个探测请求。
- 全部后端不可用时返回 502，并在状态接口暴露 `backend_health`。
- 保持零 fork，状态存在进程内存，reload 时保留计数。

涉及：`src/cfg_compile.c`（规则解析）、`src/proxy.c`（选路与重试）、
`root/etc/config/lumen`、`htdocs/.../proxy.js`。

验收：两个后端杀掉一个后请求自动切到另一个；恢复后重新纳入；`luci.lumen status`
能看到各后端健康状态。

### 3. 静态目录托管（只读）

设计：

- 新增规则类型 `type=static`，字段 `root`（目录）、`index`、`spa_fallback`。
- 只做 GET/HEAD，禁止 `..` 穿越（`realpath` 后必须仍在 `root` 之下），限制响应大小。
- 不实现 WebDAV/上传。

涉及：`src/proxy.c`、`htdocs/.../proxy.js`。

验收：目录穿越请求返回 403；大文件下载不占常驻内存（`splice` 或分块 send）。

### 4. 访问控制补强

现状：只有 IP/CIDR 白名单、黑名单。

设计：在现有规则上增加可选条件：User-Agent 正则、Referer 前缀、请求方法白名单、
单 IP 并发/速率限制（令牌桶，进程内）。全部为空时不生效，行为与现在一致。

涉及：`src/proxy.c`、`htdocs/.../proxy.js`。

验收：命中拒绝条件返回 403；未配置时性能与当前一致（无额外解析开销路径）。

## P2（视需求实现）

### 5. WOL 网络唤醒

在「服务与维护」页提供按 MAC 发送魔术包，支持广播地址配置与最近使用记录。

### 6. 动态外部端口

端口转发支持外部端口随时间漂移，并联动 DDNS 回调上报当前端口。

### 7. 定时任务

已实现内置调度器（`src/sched.c`）：到点 `fork + exec lumend <子命令>`，与 `lumen-ctl` 共用 flock 互斥，不占用主事件循环；默认不再写系统 cron（`lumen-ctl setup-cron` 保留为手动兜底）。

### 8. DDNS 多网卡 / 多地址

支持按接口选择取址来源（`wan`/`wan6`/自定义），以及多地址同时上报。

## P3（明确不做）

| 功能 | 原因 |
|---|---|
| STUN / FRP / Cloudflared 穿透 | 依赖外部服务且需常驻额外进程，攻击面大 |
| WebDAV / Samba / FTP / DLNA / FileBrowser / Rclone | 与 NAS 插件重复，256MB 内存设备性价比低 |
| Docker 管理、Web 终端 | 权限过大，不适合放进 LuCI |
| Coraza WAF、Passkey、第三方认证 | 体积与复杂度远超「轻量网关」定位 |

## 里程碑

1. 代码加固评审（当前阶段）：输出问题清单并按 P1/P2 修复，不引入新功能。
2. 证书自动部署 + 访问控制补强。
3. 反代多后端与健康检查。
4. 静态目录托管。
5. 视需求挑 P2 项。
