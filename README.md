# AI Content Tools

> 专注于 AI 内容生成、短视频自动化与工作流整理的个人工具仓库。

用于收集、整理和迭代各类 AI 内容生产相关的提示词、脚本、工作流和实践笔记。目标是把分散的经验变成可复用、可迭代的工具集。

## 🎯 目标

- 收集高质量、可复用的 AI 提示词
- 整理短视频自动生成相关的工具与脚本
- 记录验证过的内容生产工作流
- 作为个人 AI 内容实践的知识库

## 📁 目录结构

```
ai-content-tools/
├── prompts/          # 提示词与模板
│   ├── video/        # 短视频相关提示词
│   ├── text/         # 文案、标题、文案提示词
│   └── image/        # 图片生成提示词
├── scripts/          # 可运行脚本
│   ├── video/        # 短视频处理、自动生成脚本
│   └── utils/        # 通用工具脚本
├── workflows/        # 工作流记录（Markdown）
├── notes/            # 学习笔记与实践总结
├── examples/         # 示例输出或测试用例
└── README.md
```

## 🚀 快速开始

### 1. 添加提示词
把好用的提示词放到 `prompts/` 对应子目录，建议命名格式：
```
prompts/video/短视频脚本生成.md
prompts/text/标题优化.md
```

### 2. 添加脚本
把可复用的自动化脚本放到 `scripts/`，并在脚本头部注明用途和依赖。

### 3. 记录工作流
在 `workflows/` 中用 Markdown 记录完整流程，包括：
- 使用的工具
- 关键提示词
- 步骤说明
- 效果与注意事项

## 📝 建议的文件命名规范

- 提示词：`用途-版本.md`（例：`短视频脚本-v2.md`）
- 脚本：`功能_descriptive_name.py`
- 工作流：`YYYY-MM-主题.md`

## 🛠 常用工具推荐（可随时更新）

- 短视频生成：MoneyPrinterTurbo 及类似工具
- 文案生成：Claude / GPT / Grok
- 图片生成：Midjourney / Flux / SD
- 编辑与代码：Cursor

## 📊 进展记录

- [ ] 建立基础目录结构
- [ ] 收集 10+ 高质量提示词
- [ ] 整理 1-2 个可复用脚本
- [ ] 记录 3+ 个完整工作流

## 💡 使用建议

1. 每次发现好用的提示词，立刻存进来
2. 脚本做完后尽量加简单注释，方便以后复用
3. 工作流记录要写「为什么这样做」，而不只是「怎么做」

## 📎 相关仓库

- [cursor-snippets](https://github.com/nickzhang0615-2004/cursor-snippets) — Cursor 相关模板
- [personal-notes](https://github.com/nickzhang0615-2004/personal-notes) — 个人知识库

---

**开始使用：** 直接在对应目录添加文件，或把现有内容整理过来即可。
