# 幽灵翻译 · Ghost Translator

Windows 本地屏幕翻译工具。框选外文区域，再选一个字幕显示区域，让译文出现在你想看的位置。

**[下载完整模型测试版 →]([https://github.com/lxxbb223311-sudo/ghost-translator/releases/tag/v1.0.0](https://github.com/lxxbb223311-sudo/ghost-translator/releases/tag/v1.0.0-preview.1))** · [安装说明](INSTALL.md) · [模型选择](MODELS.md) · [验收范围](VALIDATION.md)

> 当前版本为 **1.0.0 预发布测试版**。完整 Qwen2.5-7B 已包含在安装包中；其他电脑、低显存显卡和 CPU 模式仍需要实际测试。

![幽灵翻译悬浮窗界面示例](preview.png)

*界面预览使用示例文案，截图时未加载翻译引擎。*

## 能做什么

- **双区域字幕**：依次框选外文识别区和译文显示区；两种浅色虚线默认常驻，可分别关闭。
- **本地识别与翻译**：英/日文 OCR + Qwen；默认翻译为简体中文，识别和推理在本地完成。
- **悬浮窗口**：可调亮暗、磨砂材质、透明度和圆角，支持置顶、紧凑显示、复制译文及历史记录。
- **清除已框选**：停止当前任务并清除两个区域，保留已加载模型与历史。
- **准备状态可见**：分别显示翻译模型与 OCR 的启动状态、进度和错误。
- **硬件与模型选择**：检测 NVIDIA 显卡、总显存、可用显存及内存；提供固定魔搭模型下载入口。

## 下载与安装

到 **[Releases 下载页面]([https://github.com/lxxbb223311-sudo/ghost-translator/releases/tag/v1.0.0](https://github.com/lxxbb223311-sudo/ghost-translator/releases/tag/v1.0.0-preview.1))**，展开 **Assets**，下载：

1. `幽灵翻译_完整模型安装版_1.0.0.exe`
2. `幽灵翻译_完整模型安装版_1.0.0-1.bin` 至 `-9.bin`，共 **9 个分包，不能漏下**。
3. 建议一并下载 `SHA256SUMS.txt` 与 `先看这里_安装与传输说明.txt`。

**EXE 与全部 .bin 放进同一个文件夹，保持原文件名，然后双击 EXE 安装。**

安装附件合计约 **17.89 GB**，展开后约 **19.91 GB**。下载和安装放在同一磁盘时，建议预留至少 **40 GB**。

`Code → Download ZIP`、`Source code (zip/tar.gz)` 和 `git clone` 取得的是本仓库的文档与校验文件，**不会下载 Releases 安装包或模型**。普通用户请使用上面的 Releases 链接。

## 运行条件

- Windows 10 2004 / Windows 11，64 位 x64。
- 已包含 Python、Qt、PyTorch CUDA 12.4 运行库、OCR 权重和完整 Qwen2.5-7B 原始权重。
- **无需另装 Python、CUDA Toolkit、Ollama 或魔搭客户端。** GPU 模式需要兼容的 NVIDIA 显卡驱动。
- GPU 加载时使用 **NF4 4-bit** 节省显存；随包保存的原始模型权重未裁剪。
- AMD / Intel 显卡目前使用 CPU 模式；CPU 较慢，建议选择小模型。

| 显存参考 | 优先考虑 | 获取方式 |
| --- | --- | --- |
| 4GB | Qwen2.5-1.5B-Instruct | [魔搭下载](https://modelscope.cn/models/Qwen/Qwen2.5-1.5B-Instruct) |
| 6GB | Qwen3-4B-Instruct-2507 | [魔搭下载](https://modelscope.cn/models/Qwen/Qwen3-4B-Instruct-2507) |
| 8GB 及以上 | Qwen2.5-7B-Instruct | 完整原始模型已内置 |

这些是选型参考，**不是兼容保证**。实际取决于当前可用显存、内存、驱动及文本长度；软件会先检查启动条件。小模型质量可能与内置 7B 不同。[查看模型目录要求](MODELS.md)

## 快速上手

1. 首次启动按检测结果选择模型，点击“保存并使用”。
2. 等待“翻译模型”和“文字识别”都显示已启动。
3. 按 **Ctrl+Alt+Q**，先框选外文识别区，再框选字幕显示区；两个区域不要重叠。
4. **F9** 暂停/恢复；“清除已框选”清除双框并停止当前任务。
5. 可修正原文并按 **Ctrl+Enter** 重新翻译；“外观与材质”可调整显示效果。

右上角关闭会收起到托盘。切换已加载的模型后，请从“更多选项”选择“退出幽灵翻译”，再重新打开。

## 当前验收范围

已从同一安装包以仅解压模式取出文件，核对全部模型/OCR 的 SHA-256；移除开发机 Python/CUDA 搜索路径后，独立 EXE 成功加载 7B、英日 OCR，并识别和翻译合成测试图片。

本次执行环境禁止写开始菜单及 HKCU 卸载注册项，因此**标准安装的快捷方式与卸载注册环节未完成验收**；实际桌面捕屏也未在该执行环境中验收。**另机、低显存和 CPU 模式未实测**。本包未作商业代码签名。完整结果见 [VALIDATION.md](VALIDATION.md)。

## 数据、源码与反馈

偏好、历史和日志保存在当前用户的 `%LOCALAPPDATA%\GhostTranslator`。安装目录的 `source` 提供应用源代码，`licenses` 提供第三方许可文件；本仓库当前用于使用文档和成品分发，不另行指定应用自有代码的新开源许可。

遇到问题可在 [Issues](https://github.com/lxxbb223311-sudo/ghost-translator/issues) 提供 Windows 版本、显卡/显存、模型名称、复现步骤和错误片段。请避免贴出私人原文或完整翻译历史。

核心组件：Qwen、EasyOCR、PyTorch、Transformers、bitsandbytes、PyQt5。感谢相关项目的贡献者。
