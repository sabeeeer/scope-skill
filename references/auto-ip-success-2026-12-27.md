# 自动 IP（Auto-IP）模式成功实例 —— 2026-12-27 原始记录（一字不差）

> 本文件是**真实成功案例的逐字记录**。每个 AI 使用本技能前必须先完整读一遍本文件，再执行任何命令（见 [SKILL.md](../SKILL.md)「必读」）。
> 本实例证明：示波器 IP 模式设为「自动」（Auto-IP）时，**用示波器 LAN 页面显示的主机名做 mDNS 解析即可直接拿到地址**，不需要盲扫网段。

## 1. 仪器信息

- 型号：Rohde & Schwarz RTB2004
- `*IDN?`：`Rohde&Schwarz,RTB2004,1333.1005k04/113121,02.202`
- 主机名（示波器 LAN 页面显示）：`R-RTB2004-13121`
- MAC（示波器 LAN 页面显示）：`00-90-b8-23-54-64`（邻居表显示 `00-90-B8-23-54-64`）
- SCPI 原始套接字端口：`5025`；VXI-11 端口：`1024`
- 自动 IP 地址：`169.254.101.84`（Auto-IP，link-local）

## 2. 示波器 LAN 页面（2026-12-27 18:01:41 屏幕原始字段）

| 字段 | 屏幕显示 |
| --- | --- |
| IP 模式 | 手动（后由用户改为「自动」，地址变为 `169.254.101.84`） |
| IP | `192.168.0.84`（手动时）→ 自动后 `169.254.101.84` |
| 子网掩码 | `255.255.255.0`（手动时） |
| 网关 | `0.0.0.0` |
| DNS 服务器 | `0.0.0.0` |
| IP 端口 | `5025` |
| VXI-11 端口 | `1024` |
| 传输 | `1 Gbps - 全双工` |
| MAC | `00-90-b8-23-54-64` |
| VISA | `???` |
| 主机名 | `R-RTB2004-13121` |
| 链接 / 状态 | 网线未插好时：链接「否」、状态「线缆未接入」（红字）；插好后协商 `1 Gbps - 全双工` |

## 3. 电脑端配置（成功时）

- 物理网卡：`Realtek Gaming GbE Family Controller`（名称「以太网」）：`Status=Up`、`MediaConnectionState=Connected`、`LinkSpeed=1 Gbps`
- 本机 IP：`192.168.0.4/24`（主地址）、`169.254.10.10/16`（辅助地址）—— 与 Auto-IP 的 `169.254.x.x` 同网段
- 路由：`169.254.0.0/16` 直连走「以太网」
- 注意：本机另有虚拟网卡「以太网 5」（`Siemens PLCSIM Virtual Ethernet Adapter`，`169.254.76.163/16`）也带 `169.254.0.0/16` 路由；必须用 `Find-NetRoute -RemoteIPAddress 169.254.101.84` 确认出口是「以太网」。

## 4. 自动 IP 地址的查找与核实（关键步骤，原始输出）

### 4.1 用示波器主机名做 mDNS 解析（不盲扫）

```powershell
Resolve-DnsName -Name R-RTB2004-13121
```

```
Name                  Type TTL Section IPAddress
----                  ---- --- ------- ---------
R-RTB2004-13121.local A    120 Answer  169.254.101.84
```

### 4.2 确认路由出口是物理网口「以太网」

```powershell
Find-NetRoute -RemoteIPAddress 169.254.101.84
```

```
InterfaceAlias IPAddress
-------------- ---------
以太网         169.254.10.10
以太网         
```

### 4.3 ping 核实（真实仪器 TTL=255）

```powershell
ping -n 2 169.254.101.84
```

```
正在 Ping 169.254.101.84 具有 32 字节的数据:
来自 169.254.101.84 的回复: 字节=32 时间=1ms TTL=255
来自 169.254.101.84 的回复: 字节=32 时间=18ms TTL=255

169.254.101.84 的 Ping 统计信息:
    数据包: 已发送 = 2，已接收 = 2，丢失 = 0 (0% 丢失)，
往返行程的估计时间(以毫秒为单位):
    最短 = 1ms，最长 = 18ms，平均 = 9ms
```

### 4.4 ARP 邻居 MAC 必须与示波器屏幕 MAC 一致

```powershell
Get-NetNeighbor -AddressFamily IPv4 | Where-Object { $_.IPAddress -eq '169.254.101.84' }
```

```
InterfaceAlias IPAddress      LinkLayerAddress  State
-------------- ---------      ----------------  -----
以太网         169.254.101.84 00-90-B8-23-54-64 Reachable
```

`00-90-B8-23-54-64` 与示波器 LAN 页面 MAC `00-90-b8-23-54-64` 完全一致 → 确认包真正到达示波器。

## 5. 成功命令与原文输出（一字不差）

```text
> python scripts/scope.py --ip 169.254.101.84 idn
仪器      : Rohde&Schwarz,RTB2004,1333.1005k04/113121,02.202
存储点数  : 10000000
采样率    : 303000 Sa/s
时基      : 0.01 s/div
水平位置  : 0 s
CH1      : 开  20 V/div  offset 0 V
```

```text
> python scripts/scope.py --ip 169.254.101.84 stats
CH1: 36408 点  min -21.7104 V  max +21.3377 V  Vpp 43.0481 V  RMS 14.694 V  mean -0.0789292 V
```

## 6. 本次踩过的坑（下次必须避免）

**首选路径（本实例验证）**：示波器 IP 模式设为「自动」(Auto-IP) → 用 LAN 页主机名做 `Resolve-DnsName -Name R-RTB2004-13121` 解析出 `169.254.101.84` → 核对 ARP MAC 与屏幕一致 → `idn`。TUN/代理开着不影响这条路径；不要一上来拿旧 IP/手动 IP 或去查代理。

1. **不得凭记忆里的旧 IP 直接连**：曾拿旧地址 `192.168.0.84`（旧记录）直接 `idn`，两次 `timed out`；地址已随网络配置变化。
2. **不得把示波器设成电脑自己的 IP**：曾把示波器设成 `192.168.0.4`（与电脑相同），会冲突且 `--ip` 连到自己；同网段必须不同主机号。
3. **TUN/代理开着不是失败原因（2026-12-27 事实）**：最终连上时 `sing-box.exe`（v2rayN 内置内核）一直在跑、`singbox_tun` 为 Up，Auto-IP 的 `169.254.101.84` 经以太网直连照常成功（ARP MAC 与屏幕一致、ping TTL=255）。所以**不要一失败就归咎 sing-box、更不要先要求用户关 TUN**。只有 ARP 为 `00-00-00-00-00-00 Incomplete` 时说明包没到示波器：优先核对示波器 LAN 页的链接状态 / 改用 Auto-IP + mDNS 主机名解析（本实例主路径），而不是折腾代理。
   **判真标准**：ARP 邻居 `State=Reachable` 且 `LinkLayerAddress == 示波器屏幕 MAC`（`00-90-B8-23-54-64`），且 ping `TTL=255`。
4. **物理层未通时改 IP/代理都没用**：示波器 LAN 页面显示「链接：否」「状态：线缆未接入」= 网线/网口硬件链路没通；电脑侧对应 `Get-NetAdapter` 的「以太网」`Status=Disconnected`、`MediaConnectionState=Disconnected`、`LinkSpeed=0 bps`。先检查电脑机身 RJ45 口 ↔ 示波器背面 LAN 口的网线。
5. **虚拟网卡会抢 169.254.0.0/16 路由**：`以太网 5`（Siemens PLCSIM 虚拟网卡）也有 `169.254.0.0/16`；用 `Find-NetRoute` 确认走的是物理「以太网」。
6. **禁止盲扫**：Auto-IP 地址从示波器主机名 mDNS 解析（`Resolve-DnsName -Name <主机名>`）或让用户看屏幕给出；`discover` 仅在用户同意后使用且不自动选地址。

## 7. 最短复现路径

```powershell
Get-NetAdapter -Physical                       # 确认「以太网」Up / 1 Gbps
Resolve-DnsName -Name R-RTB2004-13121          # 自动 IP：用示波器主机名解析出 169.254.101.84
Find-NetRoute -RemoteIPAddress 169.254.101.84  # 确认出口是「以太网」
ping -n 2 169.254.101.84                       # 真实仪器 TTL=255
Get-NetNeighbor -AddressFamily IPv4 | Where-Object { $_.IPAddress -eq '169.254.101.84' }  # MAC 与屏幕一致且 Reachable
python scripts/scope.py --ip 169.254.101.84 idn
python scripts/scope.py --ip 169.254.101.84 stats
```
