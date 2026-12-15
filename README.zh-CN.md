<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Hannis：GPU 算子、大模型推理，以及本地运行的小工具">
</picture>

[English](./README.md) · **简体中文**

你好，我是 Hannis。我通过手写 GPU 算子来弄懂大模型推理如何提速，也为自己的日常工作开发桌面端和自托管的小工具。另外，我在探索高斯泼溅在重光照和逆渲染中的应用。

## GPU 与大模型推理

**[CUDAHannis](https://github.com/HannisLee/CUDAHannis)**：同一算子分别用 PyTorch（参考实现）、Triton 和 CUDA 扩展实现，并附基准测试。涵盖 RMSNorm、2:4 激活稀疏、NVFP4 风格量化，以及 fake-FP8 因果 FlashAttention 前向计算。

**[HannisHub](https://github.com/HannisLee/HannisHub)**：在一个工作台里管理本地 GGUF 模型、GPU 监控、SSH 服务器、文件和提示词。使用 FastAPI 和 Next.js 构建。

## 小工具

| 项目 | 用途 | 技术 |
| :-- | :-- | :-- |
| [PortCLI](https://github.com/HannisLee/PortCLI) | 命令行 TCP 端口转发，由后台守护进程执行，支持 Linux 和 Windows | Rust |
| [HannisFTP](https://github.com/HannisLee/HannisFTP) | 浏览器里的双栏 SFTP 文件管理器，支持断点续传和服务器间直传 | Python |
| [Zotero Word Books](https://github.com/HannisLee/Zotero-word-books) | Zotero 插件，在 PDF 中选词并加入单词本 | TypeScript |
| [CardHannis](https://github.com/HannisLee/CardHannis) | 本地优先的任务、阻塞和工作会话记录工具 | Rust |
| [RecordHannis](https://github.com/HannisLee/RecordHannis) | Windows 轻量录音工具 | Rust、Tauri |
| [FileHannis](https://github.com/HannisLee/FileHannis) | 浏览时直接显示文件夹大小的 Windows 文件管理器 | Rust、egui |

## 开源贡献

- **[ThreeFingerDragOnWindows](https://github.com/ClementGre/ThreeFingerDragOnWindows/pull/118)**（已合并）：新增五种语言的本地化和语言选择器。
- **[FlashInfer](https://github.com/flashinfer-ai/flashinfer/pull/10536)**（审核中）：在 Mamba 算子中，按设备上限检查 vertical MTP 的共享内存大小。
