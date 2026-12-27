---
name: scope
description: 控制 R&S RTB2000 示波器（scope / oscilloscope），通过以太网 SCPI 进行连续数值观察、触发监视、波形 CSV 导出和离线分析；其他型号须先适配并验证命令。
---

# scope

## 必读（每个 AI 使用本技能前必须先完整读一遍）

**收到任何示波器请求后、执行任何命令前，必须先完整读一遍** [自动 IP 模式成功实例（2026-12-27）](references/auto-ip-success-2026-12-27.md)。该文件是一字不差的真实成功记录（自动 IP 地址 `169.254.101.84`、主机名 mDNS 解析、MAC 校验、`idn`/`stats` 原文输出和全部踩坑）。**未读该文件不得执行任何命令，也不得视为通过下方强制前置门禁。**

## 第一步：强制前置门禁（MUST，任何请求都不得跳过）

收到任何示波器请求后，**第一条命令必须是只读检查本机网卡/IP**，并把检查结果给用户看。**未通过下列全部门禁前，禁止执行 `idn`、`csv`、`watch`、`stats`、`scpi`、`discover` 或任何试探性连接**；不得凭记忆、历史记录或上次会话的 IP 直接连，也不得以"用户让直接读"为由跳过。

1. **物理网口已连通**：本机有线以太网卡状态必须是 Up（`Get-NetAdapter`）。`Disconnected` 时先让用户插好网线/确认示波器网口，不得继续。只认物理网卡，排除 `singbox_tun`、VPN/TUN、WSL/Hyper-V、PLCSIM 等虚拟网卡。
2. **同网段、不同主机号**：本机以太网 IP 与示波器 IP 网段前缀一致、子网掩码匹配、主机号不同。**严禁把示波器设成与本机完全相同的 IP**（`--ip` 会连到本机自己）；用户报来的 IP 与本机相同时，必须先指出冲突并要求改。脚本内置硬护栏 `guard_target_ip`：`--ip` 指向本机网卡地址、环回（127/8）、广播（255.255.255.255、0.0.0.0）或组播（224/4）时直接拒绝连接并打印门禁提示（此护栏只管地址，其余门禁仍须逐条核对）。
3. **路由走物理网口**：用 `Find-NetRoute -RemoteIPAddress <示波器IP>` 确认去往示波器 IP 的接口是本机物理以太网口。若被代理 TUN（如 `singbox_tun`）劫持，先请用户把该网段设为直连或关闭代理 TUN；**隧道造成的假 ping 通、端口"能连上又被关闭"不是示波器响应**，不得当作连通证据。
4. **IP 必须有可靠来源**：优先用用户在示波器屏幕上看到并明确告知的 IP；示波器为自动 IP（Auto-IP，`169.254.x.x`）而用户未报 IP 时，按[成功实例](references/auto-ip-success-2026-12-27.md)用示波器屏幕上的主机名做 mDNS 解析（`Resolve-DnsName -Name <主机名>`）取得地址，并按第 3 条核实路由与 MAC。禁止拿旧 IP 反复试连，禁止盲扫网段；`discover` 仅在用户同意后用于列候选，且不得自动选地址。自动 IP 场景必须按成功实例第 4 节的判真标准核实（ARP `State=Reachable` 且 MAC 与屏幕一致、ping `TTL=255`）。
5. **默认禁止"自动"**：不得自动猜地址、自动选择模式直接开跑、或替用户改网络/示波器设置；缺信息就按本技能给出具体填写建议后等用户确认。

不满足任一条时：停下来，结合本机实际 IP/网卡状态给出可直接照做的设置步骤（示波器 IP、子网掩码 `255.255.255.0`、网线插哪个口、代理如何绕过局域网），等用户确认后再从 `idn` 开始。

连接阶段若出现超时或"连接被仪器关闭"：先复查门禁 1～3（网卡状态、路由接口、邻居），禁止换 IP 盲试，禁止归咎于仪器。

## 先选采集模式

控制仪器前，向用户说明本次采用的模式。已知探头状态和采集目标时直接选择；只有目标仍不明确时才询问。

| 模式 | 适用情况 | 采集前确定 | 入口 |
| --- | --- | --- | --- |
| 连续 | 探头已接好，信号持续输出 | 预计变化时间与数值观察时长 `--observe` | `csv --mode continuous` |
| 触发 | 探头尚未接好，准备接入；或已接好但要抓指定边沿 | 触发通道、电平 `--trig-level`、边沿和监视窗口 `--duration` | 等待接入用 `watch`；已有信号抓单次用 `csv --mode trigger` |

连续模式默认观察 6 秒；预计第 5 秒跳变时，可用 `--observe 10` 覆盖前后。观察时长与最终波形的短时基是两回事。探头未接好时，`watch` 用 `NORMal + RUN` 预武装，不用 `RUNSingle` 长时间等待。

**时基覆盖周期用 6~10 个周期**（默认 10，脚本夹在 6~10），不要 12 周期以上：50 Hz 信号 12 周期目标会被 1-2-5 档位推到 `50 ms/div`，RTB2004 在该档进入滚动采集，STOP 后读回仅约 1 个周期且垂直填充 125% 异常，稳定检测必失败。必要时显式 `--timebase`（50 Hz 用 `--timebase 20ms`）。详见[采集与验证](references/acquisition.md)「时基覆盖周期」。

## 仪器与数据边界

- 脚本需要 Python 3.10+；Matplotlib 可选。连接、采样和控制命令按 R&S RTB2000 编写。`*IDN?` 型号保护仅放行 RTB2002/RTB2004；实际验证过的仪器是 RTB2004 固件 02.202。换型号或固件后，先逐项适配并验证命令、响应和采样数据。
- **所有判断只用 SCPI 数值**：采样数组、波形头、仪器设置和数值测量响应。X/Y 刻度、波形参数、事件和稳定性均不得依据照片、截图或 PNG 判断。PNG 仅由数值生成作为结果；`shot` 只在用户明确要求仪器截图时使用。
- 只有数值记录有效、波形稳定保持至少 10 个周期后，才写波形 CSV/PNG。无法证明有效越阈或稳定时，如实报告未保存，不得复用旧冻结记录。
- **触发监视待复验**：RTB2004 曾在 15 秒、2 V 上升沿监视中漏检用户确认的越阈事件。当前 `watch` 的测量槽轮询及二次武装路径不能视为可靠的单次事件捕获；使用前先以已知信号验证，不得把“未检出”解释成“未触发”。复验步骤见[采集与验证](references/acquisition.md)。

## 运行

在本技能目录运行。先以 `idn` 确认仪器；通过 `--ip` 或 `SCOPE_IP` 提供地址，原始 TCP 默认端口 5025。

```text
python scripts/scope.py --ip <IP> idn
python scripts/scope.py --ip <IP> csv --mode continuous --channels 1 --observe 10 --out <DIR>
python scripts/scope.py --ip <IP> watch --channel 1 --trig-slope rise --trig-level 2 --duration 15 --out <DIR>
python scripts/scope.py --ip <IP> csv --mode trigger --trig-source CH1 --trig-slope rise --trig-level <V> --out <DIR>
python scripts/scope.py analyze <CSV>
```

`discover` 只列候选地址，不自动选择仪器；`stats` 只读数值不落盘；`scpi` 直通用户指定的 SCPI 命令。完整参数以 `python scripts/scope.py --help` 和子命令 `--help` 为准。

## 按需读取

- **必读**（每个 AI 使用前先读）：[自动 IP 模式成功实例（2026-12-27）](references/auto-ip-success-2026-12-27.md) —— 连接、核实链路、`idn`/`stats` 原文与踩坑记录。
- 调整采集、刻度、有效性阈值或排查触发时，读[采集与验证](references/acquisition.md)。
- 适配型号、检查命令与网络响应时，读[RTB2000 SCPI 实测参考](references/scpi-rtb2000.md)。其中的 IP 和响应属于一次实测，不是通用默认值。
- 修改脚本后运行 `python tests/test_scope.py`；修改本入口后运行 Codex 内置 `skill-creator/scripts/quick_validate.py`。
