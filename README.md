# scope 示波器技能

本仓库提供 R&S RTB2000 示波器的以太网 SCPI 数值采集脚本。采集模式、纯数值判据和已知触发监视缺陷以 [SKILL.md](SKILL.md) 为准；命令行可用参数以脚本 `--help` 为准。

```text
python scripts/scope.py --help
python tests/test_scope.py
```

需要 Python 3.10+；Matplotlib 可选。首次使用请按 [RECOVER.md](RECOVER.md) 找到仪器地址并核对 `*IDN?`。SCPI 命令实测记录在 [references/scpi-rtb2000.md](references/scpi-rtb2000.md)，采集细节和待复验步骤在 [references/acquisition.md](references/acquisition.md)。

本 Git 仓库是维护源；Codex 的 `~/.codex/skills/scope` 为同步副本。本仓库不保存测量产物或仪器配置，范围见 [IRREPLACEABLE.md](IRREPLACEABLE.md)。
