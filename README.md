<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="Hannis: GPU kernels, LLM inference, and small tools that stay local">
</picture>

**English** · [简体中文](./README.zh-CN.md)

Hi, I'm Hannis. I write GPU kernels to understand how LLM inference gets fast, and I build small desktop and self-hosted tools for my own daily work. I'm also exploring Gaussian splatting for relighting and inverse rendering.

## GPU and LLM inference

**[CUDAHannis](https://github.com/HannisLee/CUDAHannis)**: custom operators implemented side by side as a PyTorch reference, a Triton kernel and a CUDA extension, with benchmarks. Covers RMSNorm, 2:4 activation sparsity, NVFP4-style quantization and a fake-FP8 causal FlashAttention forward pass.

**[HannisHub](https://github.com/HannisLee/HannisHub)**: one dashboard for local GGUF models, GPU monitoring, SSH servers, files and prompts. Built with FastAPI and Next.js.

## Tools

| Project | What it does | Built with |
| :-- | :-- | :-- |
| [PortCLI](https://github.com/HannisLee/PortCLI) | TCP port forwarding from the command line, run by a background daemon on Linux and Windows | Rust |
| [HannisFTP](https://github.com/HannisLee/HannisFTP) | Dual-pane SFTP file manager in the browser, with resumable and server-to-server transfers | Python |
| [Zotero Word Books](https://github.com/HannisLee/Zotero-word-books) | Zotero plugin that saves words you select in a PDF to a word list | TypeScript |
| [CardHannis](https://github.com/HannisLee/CardHannis) | Local-first tracker for tasks, blockers and work sessions | Rust |
| [RecordHannis](https://github.com/HannisLee/RecordHannis) | Lightweight audio recorder for Windows | Rust, Tauri |
| [FileHannis](https://github.com/HannisLee/FileHannis) | Windows file manager that shows folder sizes as you browse | Rust, egui |

## Open source contributions

- **[ThreeFingerDragOnWindows](https://github.com/ClementGre/ThreeFingerDragOnWindows/pull/118)** (merged): added localization in five languages and a language selector.
- **[FlashInfer](https://github.com/flashinfer-ai/flashinfer/pull/10536)** (open): check the vertical MTP shared-memory size against the device limit in the Mamba kernels.
