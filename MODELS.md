# 硬件与模型

完整安装包包含 Qwen2.5-7B-Instruct 的原始 Transformers 权重；GPU 运行时执行 NF4 4-bit 量化，并非把原始模型文件裁剪后再分发。

| 模型 | 原始下载量约 | 显卡参考 | 页面 |
| --- | --- | --- | --- |
| Qwen2.5-1.5B-Instruct | 3.1GB | 4GB 优先 | https://modelscope.cn/models/Qwen/Qwen2.5-1.5B-Instruct |
| Qwen3-4B-Instruct-2507 | 8.1GB | 6GB 优先 | https://modelscope.cn/models/Qwen/Qwen3-4B-Instruct-2507 |
| Qwen2.5-7B-Instruct | 15.24GB | 8GB 以上可尝试 | 已内置；https://modelscope.cn/models/Qwen/Qwen2.5-7B-Instruct |

这些只是参考，软件检查的是当前可用显存，而不只是显卡标称容量。正在运行的游戏或其他模型会影响可用空间。低显存与 CPU 模式尚未实机验收。

程序中打开“更多选项 → 硬件与模型”，可以重新检测、打开固定魔搭页面及选择本地目录。不会自动在后台下载大量模型文件。

## 下载格式

下载完整的 Transformers 模型仓库，包含 config.json、tokenizer.json、tokenizer_config.json、所有 safetensors 权重，以及模型提供的索引/词表等文件。选择含 config.json 的那一层目录。

本版支持对应的 Qwen2.5/Qwen3 Transformers 模型，**不支持 GGUF 文件**。缺少分片时会提示补齐，不会加载残缺模型。

AMD/Intel 显卡目前走 CPU 模式。CPU 模式需要更多系统内存，速度也更慢，建议使用小模型。已加载模型切换后需彻底退出程序再重新启动。
