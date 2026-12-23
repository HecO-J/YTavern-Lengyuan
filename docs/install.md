# 加装泠鸢示范角色包

先按 [YTavern 安装指南](https://github.com/HecO-J/YTavern/blob/main/docs/install.md)准备好主框架。下面以 Windows 64 位、Python 3.11 和 YTavern v0.1.2 为例。角色包资源版本为 v0.1.1，单独维护。

## 从旧版换用新版

本版调整了衣装和主题资源。已安装 v0.1.0 的用户可继续使用原目录。若要换用 v0.1.1，请先在「设置 → 记忆 → 数据库快照」创建快照，退出酒馆，备份实际使用的 `user_data`、自建角色和素材。

在新目录安装框架，再按下方步骤加装新版角色包。使用独立资料目录验证角色和衣装后，再用备份副本核对对话与设置。不要将旧版衣装、主题目录或旧版资源清单合并到新目录。需要恢复时，退出新版，使用原安装目录与原资料。

两个版本的基础资源包和衣装包同名，内容不同。离线安装请使用新版的 `yousa_core_media.zip` 和 `yousa_stage_outfits.zip`。两份语音权重包内容未变，校验值一致时可复用。

## 准备目录

下载[角色包主分支源码 ZIP](https://github.com/HecO-J/YTavern-Lengyuan/archive/refs/heads/main.zip) 并解压。将直接包含 `characters/` 与 `assets_manifest.json` 的文件夹命名为 `demo-pack`，与框架目录放在一起。

```text
安装目录/
├─ YTavern/
│  ├─ start.bat
│  └─ tools/
├─ demo-pack/
│  ├─ characters/
│  └─ assets_manifest.json
└─ demo-zips/             仅离线加装需要
```

退出运行中的酒馆，在框架目录打开 PowerShell。按以下两种方式任选其一。

## 在线加装

只有集成显卡或只需要立绘、Live2D 时，可先安装最小档。

```powershell
& .\.venv\Scripts\python.exe -B -X utf8 tools/setup_tavern.py --install-pack "..\demo-pack" --profile minimal
```

如已安装框架的 `standard` 或 `full` 档位，将命令末尾的 `minimal` 改为对应档位。标准档和完整档均含 9 套 3D 衣装。安装器会下载所需资源，并按[角色资源清单](../assets_manifest.json)核对 SHA256。

## 离线加装

在可联网的电脑上，从[角色包 v0.1.1 发布页](https://github.com/HecO-J/YTavern-Lengyuan/releases/tag/v0.1.1)下载需要的附件。选择更高档位时，需同时准备所有较低档位的附件。

| 档位 | 本档新增的附件 | 累计数量 |
| --- | --- | ---: |
| `minimal` | `yousa_core_media.zip` | 1 |
| `standard` | `yousa_stage_outfits.zip`、`yousa_cosyvoice3_lora.zip` | 3 |
| `full` | `yousa_gsv_weights.zip` | 4 |

将这些 ZIP 原样放入目标电脑的 `demo-zips` 文件夹，保留原文件名，无需解压。下方命令以完整档为例，其他档位请将 `full` 改为实际档位。

```powershell
& .\.venv\Scripts\python.exe -B -X utf8 tools/setup_tavern.py --install-pack "..\demo-pack" --profile full --local-dir "..\demo-zips"
```

已装好框架时，加装角色无需另备 Python 依赖。若框架也要离线安装，请事先按[主框架指南](https://github.com/HecO-J/YTavern/blob/main/docs/install.md)准备通用资源、依赖及校验表。

## 切换角色与升档

双击框架的 `start.bat`，打开「设置 → 角色档案 → 当前角色包」，选择泠鸢。在「设置 → 关于 → 角色包来源」核对版本 `v0.1.1` 和来源 `HecO-J/YTavern-Lengyuan`。

升档时先退出酒馆，按主框架指南补齐相应档位的通用资源，再用相同档位重新执行角色包加装命令。离线升档时需保留较低档位的 ZIP，使安装器能校验全部资源。若出现文件冲突，先保留本地资料，按[常见问题](faq.md)核对。

[返回角色包首页](../README.md)
