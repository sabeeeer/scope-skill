---
name: scope
description: 控制 R&S RTB2000 示波器（scope / oscilloscope），通过以太网 SCPI 进行连续数值观察、触发监视、波形 CSV 导出和离线分析；其他型号须先适配并验证命令。
---

# scope

## 第一步：先核对本机与示波器 IP 网段

首次连接示波器前，**第一步优先查看本机以太网 IP 并询问用户**：本电脑的 IP 地址与示波器的 IP 地址是否处于**同一网段**（网段前缀与子网掩码一致、主机号不同，不可设成完全相同的 IP 以免冲突；Raw SCPI 端口保持默认 `5025`，VXI-11 端口保持默认 `1024`），**不要一上来就盲扫网段**。

- 若用户尚未配置或示波器处于自动 IP，先结合本机以太网 IP 给出可直接填写的手动 IP / 子网掩码建议，请用户设置成同一网段并确认网口连通后，再执行 `idn` 与后续操作。

## 先选采集模式

控制仪器前，向用户说明本次采用的模式。已知探头状态和采集目标时直接选择；只有目标仍不明确时才询问。

| 模式 | 适用情况 | 采集前确定 | 入口 |
| --- | --- | --- | --- |
| 连续 | 探头已接好，信号持续输出 | 预计变化时间与数值观察时长 `--observe` | `csv --mode continuous` |
| 触发 | 探头尚未接好，准备接入；或已接好但要抓指定边沿 | 触发通道、电平 `--trig-level`、边沿和监视窗口 `--duration` | 等待接入用 `watch`；已有信号抓单次用 `csv --mode trigger` |

连续模式默认观察 6 秒；预计第 5 秒跳变时，可用 `--observe 10` 覆盖前后。观察时长与最终波形的短时基是两回事。探头未接好时，`watch` 用 `NORMal + RUN` 预武装，不用 `RUNSingle` 长时间等待。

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

- 调整采集、刻度、有效性阈值或排查触发时，读[采集与验证](references/acquisition.md)。
- 适配型号、检查命令与网络响应时，读[RTB2000 SCPI 实测参考](references/scpi-rtb2000.md)。其中的 IP 和响应属于一次实测，不是通用默认值。
- 修改脚本后运行 `python tests/test_scope.py`；修改本入口后运行 Codex 内置 `skill-creator/scripts/quick_validate.py`。
