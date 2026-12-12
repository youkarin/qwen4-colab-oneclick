# Qwen4-35B-A3B Colab 一键部署

用于在 Google Colab 网页端一键启动 **Qwen4-35B-A3B** 无审查推理服务（OpenAI 兼容 API），支持 **Infernix**（主路线）与 **SGLang**（备选路线）。

## 一键在 Colab 打开

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/youkarin/qwen4-colab-oneclick/blob/main/Qwen4_35B_A3B_Colab_OneClick.ipynb)

## 使用步骤

1. 点击上方 **Open in Colab** 按钮打开笔记本。
2. 菜单栏 **代码执行程序 → 更改运行时类型**，选择 **G4（推荐，96GB 显存）** 或 **H100 / A100**。
3. 在单元格 1 选择引擎（默认 `infernix`，若编译失败可切 `sglang`）和公网穿透方式（默认 `cloudflared` 临时 HTTPS，也支持填自己的 `frp` 服务器）。
4. 点击 **代码执行程序 → 全部运行**。
5. 跑完单元格 7 后，复制输出的 `Base URL` 和 `API Key` 即可填入本地 Agent 或任意 OpenAI 兼容客户端。

## 参考仓库与权重

- 推理引擎：[Wallawalla47/Infernix](https://github.com/Wallawalla47/Infernix)（Linux 编译要求 CUDA Toolkit 13.4+；笔记本内置自动检测与安装尝试，并保留 SGLang 备选切换）
- Infernix 权重：[yanauto/Qwen4-35B-A3B-Heretic-NVFP4-Dense8-Infernix](https://huggingface.co/yanauto/Qwen4-35B-A3B-Heretic-NVFP4-Dense8-Infernix)
- SGLang 备选权重：[dealignai/Qwen4-35B-A3B-UNCENSORED-NVFP4](https://huggingface.co/dealignai/Qwen4-35B-A3B-UNCENSORED-NVFP4)
- 穿透方案：`cloudflared`（免 VPS 临时测试）或 `frp`（自建 VPS + Caddy HTTPS）
