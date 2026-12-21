# YTavern 官方示范角色包 · 泠鸢

这个仓库为 [YTavern 通用框架](https://github.com/HecO-J/YTavern) 提供泠鸢示范角色。角色包版本为 `v0.1.0`，内置 v54 角色卡、100 条世界书条目、专用预设和 75 条背景记忆。角色形象、声音和舞台资源按需下载。请先阅读[素材使用说明](LICENSE-ASSETS.md)。

## 三步安装

以下命令适用于 Windows 64 位和 Python 3.11。示例使用最小档。选择其他档位时，两条安装命令使用相同的档位。

1. 从 [YTavern v0.1.0](https://github.com/HecO-J/YTavern/releases/tag/v0.1.0) 获取框架源码并解压。在能看到 `start.bat` 的目录打开 PowerShell，运行下方命令。已装好同版框架的用户可以直接进行第二步。

   ```powershell
   python tools/setup_tavern.py --profile minimal
   ```

2. 下载[同版示范角色包源码](https://github.com/HecO-J/YTavern-Lengyuan/archive/refs/tags/v0.1.0.zip)，把解压后直接包含 `characters` 和 `assets_manifest.json` 的文件夹命名为 `YTavern-Lengyuan`，与框架文件夹并排放置。退出酒馆，回到框架目录执行一条命令。

   ```powershell
   & .\.venv\Scripts\python.exe -B -X utf8 tools/setup_tavern.py --install-pack "..\YTavern-Lengyuan" --profile minimal
   ```

3. 双击框架的 `start.bat`，在「设置 → 角色档案」中选择泠鸢。打开「设置 → 关于」，核对角色包版本 `v0.1.0` 和来源 `HecO-J/YTavern-Lengyuan`。首次聊天需要在本机网页中接入对话模型。已有同名角色覆盖会优先读取，请保留个人资料。

## 选择档位

表内体积为同版 ZIP 的累计下载量，1 MiB 等于 1,048,576 字节。源码、Python 依赖、语音引擎和底模另计。

| 档位 | 角色资源 | 角色包下载量 | 含通用框架资源 |
| --- | --- | ---: | ---: |
| `minimal` | 立绘、主题、Live2D、参考音与音效 | 1 包 · 44.57 MiB | 3 包 · 60.78 MiB |
| `standard` | 最小档全部内容，另含 10 套 3D 衣装与 CosyVoice 3 LoRA 权重 | 3 包 · 205.34 MiB | 6 包 · 256.51 MiB |
| `full` | 标准档全部内容，另含 GPT-SoVITS 两份权重 | 4 包 · 494.71 MiB | 7 包 · 545.89 MiB |

标准档和完整档的 3D 播放器由框架提供。语音朗读还需按[框架安装指南](https://github.com/HecO-J/YTavern/blob/v0.1.0/.agents/skills/setup-tavern/SKILL.md)准备对应的语音环境。想补齐同版高档资源时，先补齐框架对应档位，再用更高档位重跑第二步。

## 使用本地 ZIP 加装

已安装框架时，可在另一台联网电脑从[本仓同版 Release](https://github.com/HecO-J/YTavern-Lengyuan/releases/tag/v0.1.0) 下载所选档位的全部角色资源包。保留原文件名，无需解压。将它们放在与框架目录并列的 `lengyuan-zips` 文件夹。

| 最低档位 | 需要新增的附件 |
| --- | --- |
| `minimal` | `yousa_core_media.zip` |
| `standard` | `yousa_stage_outfits.zip`、`yousa_cosyvoice3_lora.zip` |
| `full` | `yousa_gsv_weights.zip` |

例如，准备好 4 份 ZIP 后，在已安装完整档通用框架的目录中执行以下命令。

```powershell
& .\.venv\Scripts\python.exe -B -X utf8 tools/setup_tavern.py --install-pack "..\YTavern-Lengyuan" --profile full --local-dir "..\lengyuan-zips"
```

安装器按[资源清单](assets_manifest.json)校验 SHA256。下载中断可以重跑原命令。遇到校验失败，请核对文件和版本，重新获取有问题的 ZIP。遇到同名角色或本地改动冲突时请保留现场，勿删除用户资料。初装框架也需要断网时，先按框架指南单独准备通用 ZIP 和 Python 离线依赖。

## 使用范围

[MIT 许可](LICENSE)只覆盖本仓自有脚本和配置。角色文本、记忆、图像、模型、声音和权重等另见[素材使用说明](LICENSE-ASSETS.md)。AI 生成的对话或声音不代表本人言论。
