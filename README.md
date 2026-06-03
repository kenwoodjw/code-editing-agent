# AI Code-Editing Agent

一个基于 Go 编写的 AI 编程助手，使用 Anthropic 兼容 API（DeepSeek 模型），能够通过对话方式帮你**读取文件、列出目录、编辑文件**。

## 功能概述

程序启动后进入交互式对话模式，AI 可以调用以下三个工具：

| 工具 | 功能 |
|---|---|
| `read_file` | 读取指定文件的内容 |
| `list_files` | 列出目录中的文件和子目录 |
| `edit_file` | 编辑文件（替换指定文本），若文件不存在则创建新文件 |

## 如何运行

### 前提条件

- Go 1.24+
- 设置 Anthropic API 密钥环境变量（`ANTHROPIC_API_KEY`）

### 步骤

```bash
# 1. 下载依赖
go mod download

# 2. 运行
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_API_KEY=your-deepseek-api-key
go run main.go
```

### 使用方式

运行后，终端会显示提示符 `You:`，直接输入你的需求即可，例如：

```
You: 列出当前目录的文件
You: 写一个 hello.py 输出 Hello World
```

输入 `Ctrl+C` 退出程序。

## 项目结构

```
.
├── main.go          # 主程序：Agent 逻辑、工具定义、API 调用
├── go.mod / go.sum  # Go 模块依赖
└── README.md        # 本文件
```

## 技术要点

- 使用 `anthropic-sdk-go` 调用 Anthropic Messages API
- 模型配置为 `deepseek-v4-pro`
- 工具通过 JSON Schema 自动生成参数校验
- Agent 循环：接收用户输入 → 调用 LLM → 执行工具 → 返回结果 → 继续对话

source by https://ampcode.com/notes/how-to-build-an-agent