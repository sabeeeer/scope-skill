# AI 入口

本仓库的技能说明以 [SKILL.md](SKILL.md) 为唯一母本。使用或修改示波器采集流程前先读它；按需再读其中链接的 `references/` 文件。不要在本文件维护第二套模式、参数或质量门限。

本 Git 仓库是维护源。Codex 安装目录 `~/.codex/skills/scope` 是同步副本；修改后应核对两处 `SKILL.md`、`references/`、`scripts/` 和 `tests/` 一致。

换机恢复见 [RECOVER.md](RECOVER.md)，无法从仓库恢复的项目见 [IRREPLACEABLE.md](IRREPLACEABLE.md)。

在 Windows 上运行 Codex 内置 `quick_validate.py` 前，先设当前进程环境变量 `PYTHONUTF8=1`；该校验器未显式指定读取编码，默认 GBK 环境可能报 `UnicodeDecodeError`。
