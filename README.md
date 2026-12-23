# YTavern 示范角色包 · 泠鸢yousa

本角色包需配合 [YTavern 主框架](https://github.com/HecO-J/YTavern) 运行。内置角色档案、100 条世界书条目、专用预设与 75 条背景记忆，按安装档位提供立绘、主题、Live2D、9 套 3D 衣装和语音微调权重。

> **授权与使用范围**　本包为粉丝自制的非官方同人作品，已获泠鸢yousa创作组许可，可免费公开供个人学习与非商业互动体验。**禁止商用或打包售卖。请勿将 AI 生成的对话、声音或画面冒充本人言行传播。** 详见[素材使用说明](ASSETS-NOTICE.md)与[代码许可](LICENSE)。

[快速安装](#快速安装推荐交给-ai-助手) · [档位与资源](#档位与资源体积) · [更新日志](CHANGELOG.md) · [素材使用说明](ASSETS-NOTICE.md) · [反馈与交流](#反馈与交流)

---

![国风喜鹊 Ⅱ · Live2D 湖畔晨景](docs/images/lengyuan-showcase.webp)

![天文馆星空猫 · Unity 3D 剧场](docs/images/lengyuan-stage.webp)

*以上为实机截图，使用虚构的演示对话。*

---

## 快速安装（推荐交给 AI 助手）

推荐搭配 **YTavern v0.1.2** 使用。当前角色包为 **[v0.1.1](https://github.com/HecO-J/YTavern-Lengyuan/releases/tag/v0.1.1)**。

已安装旧版的用户可继续使用原目录。如需换用新版，请按[安装指南](docs/install.md#从旧版换用新版)在新目录安装，避免覆盖原有资料。

可以将下面的指令复制给 **Codex、Claude Code、Antigravity 或 Cursor** 等 AI 助手。

```text
请帮我部署 YTavern 主框架（https://github.com/HecO-J/YTavern）并加装「YTavern 示范角色包 · 泠鸢yousa」（https://github.com/HecO-J/YTavern-Lengyuan）。

1. 先询问安装目录。如我未指定，请推荐一个空间充足的非 C 盘目录，确认后再将两个仓库并排放置。若已有主框架，请先核对版本和安装位置。
2. 阅读主框架内的 `.agents/skills/setup-tavern/SKILL.md`，先检查本机配置，用通俗中文说明适合安装的档位（minimal / standard / full）。若我表示不熟悉或由你决定，请根据本机硬件选择最稳妥的档位，完成框架和角色包安装。
3. 安装完成后启动服务、打开网页，并指引我切换到泠鸢角色包。遇到填写模型 API 密钥、可能产生费用的连接测试，或涉及改动、覆盖或删除本地已有资料的操作时，请暂停并引导我亲自确认，不要代为执行。
```

<details>
<summary>手动安装与本地 ZIP 离线加装步骤</summary>

以下命令适用于 Windows 64 位和 Python 3.11，以 `minimal` 为例。请给框架与角色包选择相同档位。

1. 按 [YTavern 安装指南](https://github.com/HecO-J/YTavern/blob/main/docs/install.md) 安装主框架。已安装的用户可直接进行下一步。
2. 下载[本仓主分支源码 ZIP](https://github.com/HecO-J/YTavern-Lengyuan/archive/refs/heads/main.zip)，解压后将直接包含 `characters/` 和 `assets_manifest.json` 的文件夹命名为 `demo-pack`，与框架目录并排放置。
3. 退出酒馆，在含 `start.bat` 的框架目录中打开 PowerShell。在线加装时直接执行以下命令。离线加装时，先按[资源清单与离线步骤](docs/install.md)将所选档位的 ZIP 放入同级 `demo-zips` 文件夹，并在命令末尾加上 `--local-dir "..\demo-zips"` 再运行。

   ```powershell
   & .\.venv\Scripts\python.exe -B -X utf8 tools/setup_tavern.py --install-pack "..\demo-pack" --profile minimal
   ```

4. 双击 `start.bat`，在「设置 → 角色档案 → 当前角色包」选择泠鸢。首次聊天需要在本机网页里接入对话模型。

</details>

---

## 档位与资源体积

下表列出各档资源压缩包的累计下载量。源码、Python 依赖、语音运行环境和底模另计。

| 档位 | 角色包包含内容 | 角色包下载量 | 含主框架合计 |
| :--- | :--- | ---: | ---: |
| **`minimal`** | 立绘、主题、Live2D、参考音与音效 | 1 包 · 44.47 MiB | 3 包 · 60.72 MiB |
| **`standard`** | 最小档全部内容，另含 9 套 3D 衣装与 CosyVoice 3 LoRA 权重 | 3 包 · 195.35 MiB | 6 包 · 246.56 MiB |
| **`full`** | 标准档全部内容，另含 GPT-SoVITS 两份权重 | 4 包 · 484.73 MiB | 7 包 · 535.94 MiB |

> 主框架的 `standard` 和 `full` 档位提供 3D 舞台播放器。使用本地语音朗读前，请按[框架安装指南](https://github.com/HecO-J/YTavern/blob/main/docs/install.md)另行准备对应的语音环境。

[加装、升档与离线安装](docs/install.md) · [常见问题](docs/faq.md)

---

## 反馈与交流

- 角色设定、世界书、记忆或素材相关问题，请在[本仓 Issues](https://github.com/HecO-J/YTavern-Lengyuan/issues/new/choose) 反馈。使用求助和作品分享请前往 [Discussions](https://github.com/HecO-J/YTavern-Lengyuan/discussions)。
- 主框架程序、安装器或通用功能问题，请前往 [YTavern 主仓 Issues](https://github.com/HecO-J/YTavern/issues/new/choose)。

---

## 关于本角色包

本仓库由粉丝制作，是基于 YTavern 的非官方、非营利同人技术演示包。本项目已向泠鸢yousa创作组报备，获得非营利二次创作许可，可公开供粉丝免费体验。

泠鸢yousa 本人的姓名、肖像及声音权益由本人依法享有。角色形象、音乐作品、录音、插画、模型等相关权益分别归泠鸢yousa 本人、官方团队及其他相关权利人所有。

请遵守泠鸢官方现行二次创作规范及各项素材的原有许可。如官方或相关权利人要求修改或下架，我们将第一时间配合处理。

本仓库自有脚本与配置采用 [PolyForm Noncommercial 1.0.0](LICENSE) 许可（Copyright © 2026 HecO-J）。角色与素材另有使用限制。生成内容可能存在偏差，不代表本人观点或言论。

[泠鸢yousa 的哔哩哔哩官方空间](https://space.bilibili.com/282994) · [素材使用与署名说明](ASSETS-NOTICE.md)
