# TypeScript Vite React Antd OpenAI Compat Qwen3 0.6B Summarizer Compress Demo

## 简介

这个 Demo 演示如何把 `qwen3-0.6b-summarizer` 接到一个本地网页压缩器。

它重点不是保细节，而是看极限压缩率，一般只输出一句很短的摘要。

## 快速开始

### 环境要求

- Node.js 20+
- pnpm
- Python 3.10+
- 已在本机运行的 OpenAI 兼容模型服务

### 运行

```bash
cd /Users/peng.li/workspace/freewind-demos/typescript-vite-react-antd-openai-compat-qwen3-0.6b-summarizer-compress-demo
pnpm run dev
```

默认地址：

- 前端：`http://127.0.0.1:46412`
- 后端：`http://127.0.0.1:39412`

## 注意事项

- 这个 demo 不直接本地载入模型。
- 它更像一句话总结器，不适合验证复杂 memory 保真。
- 英文效果通常比中文稳定。

## 教程

1. 关键概念、背景

如果你只关心“旧对话先缩成一句，再拼回主 prompt”，这个 demo 最值得对比。

2. demo 原理

前端在 [src/App.tsx](/Users/peng.li/workspace/freewind-demos/typescript-vite-react-antd-openai-compat-qwen3-0.6b-summarizer-compress-demo/src/App.tsx:1) 收集输入，后端在 [server/main.py](/Users/peng.li/workspace/freewind-demos/typescript-vite-react-antd-openai-compat-qwen3-0.6b-summarizer-compress-demo/server/main.py:1) 依据 [demo.config.json](/Users/peng.li/workspace/freewind-demos/typescript-vite-react-antd-openai-compat-qwen3-0.6b-summarizer-compress-demo/demo.config.json:1) 决定上游地址、模型名与 prompt。

3. 关键代码解读

这个 demo 固定要求模型输出单句，所以很容易和别的 demo 做 token 对比。
