# 角色包常见问题

## 框架和角色包版本不同，是否需要重装？

YTavern v0.1.2 可以配合泠鸢示范角色包 v0.1.1 使用。框架和角色包分别更新。已装旧版可继续使用。若要换用新版，请按[安装指南](install.md#从旧版换用新版)另建目录，保留原安装和资料。

## 看不到泠鸢角色

请先退出酒馆，确认 `--install-pack` 指向的目录下能直接看到 `characters/` 和 `assets_manifest.json`。如果解压后多了一层文件夹，请改用内层目录。重新执行[加装命令](install.md)，待安装结束后启动酒馆，在「设置 → 角色档案 → 当前角色包」中切换。

## 下载中断或校验失败

下载中断时可以重跑原命令。校验失败时，按[资源清单](../assets_manifest.json)核对文件名和版本，从[角色包发布页](https://github.com/HecO-J/YTavern-Lengyuan/releases/tag/v0.1.1)重新取得对应 ZIP。离线安装需准备当前档位和所有较低档位的附件。

## 提示同名角色或文件冲突

请保留已有角色、覆盖文件和个人资料，先备份，再核对角色包来源、版本以及提示中列出的文件。不要删除个人资料来绕过检查。如需反馈，请只提供去除个人路径的报错摘要。

## 可以使用 Live2D，但没有 3D 舞台或声音

- **3D 舞台**需要主框架提供的播放器和角色包提供的衣装。两者都需安装到 `standard` 或 `full` 档位，并使用兼容的显卡。
- **语音朗读**需要语音运行环境与对应的权重。`standard` 提供 CosyVoice 3 LoRA 权重，`full` 另含 GPT-SoVITS 两份权重。请按[框架安装指南](https://github.com/HecO-J/YTavern/blob/main/docs/install.md)准备语音环境与底模，再到「设置 → 语音朗读」核对引擎状态。

## 如何反馈问题？

角色档案、记忆或素材问题可提交到[角色包 Issues](https://github.com/HecO-J/YTavern-Lengyuan/issues/new/choose)。启动、安装器和通用功能请先查看[主框架常见问题](https://github.com/HecO-J/YTavern/blob/main/docs/faq.md)。公开反馈前请隐去账号、密钥、私人对话和本机路径，避免上传完整日志、备份或诊断包。

[返回角色包首页](../README.md)
