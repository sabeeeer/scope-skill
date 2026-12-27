# scope 换机恢复

本仓库是技能的维护源。拿到仓库后，先确认 Python 3.10+，再运行：

```text
git clone https://github.com/sabeeeer/scope-skill.git scope-skill
cd scope-skill
python scripts/scope.py --help
python tests/test_scope.py
```

在 Codex 中使用时，把仓库工作树复制到 `~/.codex/skills/scope`（不含 `.git`）；在其他工具中，按其技能目录约定安装，或直接从仓库运行 `scripts/scope.py`。只在本仓库维护源文件，更新后再同步安装副本。

## 重建仪器连接

1. 在示波器 LAN 页面读当前 IP 与 SCPI 端口；示波器为自动 IP（Auto-IP，`169.254.x.x`）时，用 LAN 页面显示的主机名做 mDNS 解析（`Resolve-DnsName -Name <主机名>`），完整成功实例见 [references/auto-ip-success-2026-12-27.md](references/auto-ip-success-2026-12-27.md)。照片和旧文档中的 IP 仅是历史实测值；`discover` 仅在用户同意后用于列候选，不要盲目扫网段。
2. 确认电脑网卡与仪器网络可达；直连且仪器为 `169.254.x.x/16` 时，电脑也需同网段地址。
3. 运行 `python scripts/scope.py --ip <IP> idn`，确认型号与固件。原始 TCP 默认端口 5025；可用全局 `--port` 或 `SCOPE_PORT` 指定。
4. 首次采集前读 [SKILL.md](SKILL.md) 选择模式。脚本针对 RTB2002/RTB2004 限定型号，实际验证过 RTB2004 固件 02.202；换型号或固件需逐项验证连接、采样和控制命令。触发监视仍有漏检记录，见 [采集与验证](references/acquisition.md)。

`--ip` 或 `SCOPE_IP` 提供地址；`discover` 只列候选，不会自动选中。波形数据通过 TCP 5025 的 SCPI 原始套接字读取，不需要 pyvisa。`CHANnel<n>:DATA?` 需先冻结采集；脚本的采集子命令会处理。通信超时后先检查网线、仪器地址和端口，再考虑调大 `--query-timeout`。

示波器本体、固件、探头、本机网络配置及历史 CSV/PNG 不随仓库恢复，见 [IRREPLACEABLE.md](IRREPLACEABLE.md)。
