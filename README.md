# DeepTutor 安装与使用完全指南

> HKUDS/DeepTutor — Agent-Native 个性化学习助手
> 
> GitHub: https://github.com/HKUDS/DeepTutor
> 
> Stars: 13k+ | License: Apache-2.0 | Language: Python + TypeScript

---

## 这是什么？

DeepTutor 是香港大学数据科学实验室（HKUDS）开源的 AI 学习助手，不是简单的聊天机器人，而是一个 **Agent-Native** 架构的学习平台。

核心能力：
- **5 种模式合一**：对话、深度解题、测验生成、深度研究、数学动画
- **TutorBot**：可自定义的自主导师，有记忆、有人格、会进化
- **AI 协作编辑器**（Co-Writer）：Markdown 编辑器 + AI 协作
- **引导式学习**：上传资料 → 自动生成学习路径
- **知识库**：上传 PDF/MD/TXT，RAG 驱动，所有对话都能引用
- **持久记忆**：跨会话记住你的学习习惯和进度

---

## 环境要求

| 项目 | 要求 |
|------|------|
| Python | 3.11+ |
| Node.js | 18+ |
| conda 或 venv | 推荐用 conda |
| 操作系统 | macOS / Linux / Windows |
| 内存 | 建议 8GB+ |

---

## 安装方式

### 方式一：引导式安装（推荐新手）

```bash
# 克隆仓库
git clone https://github.com/HKUDS/DeepTutor.git
cd DeepTutor

# 创建 Python 环境
conda create -n deeptutor python=3.11 && conda activate deeptutor

# 或者用 venv
# python -m venv .venv && source .venv/bin/activate

# 启动引导脚本
python scripts/start_tour.py
```

`start_tour.py` 是一个交互式脚本，会自动：
1. 选择依赖配置（Web 模式或 CLI 模式）
2. 安装所有依赖（pip + npm）
3. 引导你配置 LLM、Embedding、搜索引擎
4. 实时测试连接是否正常
5. 配置完成后自动启动服务

**Web 模式**（推荐）：安装完成后自动打开浏览器，四步引导配置 LLM 和 Embedding。

**CLI 模式**：全程终端交互，不需要浏览器。

完成后访问 http://localhost:3782 即可使用。

---

### 方式二：手动安装

适合想完全掌控每一步的用户。

```bash
# 1. 克隆仓库
git clone https://github.com/HKUDS/DeepTutor.git
cd DeepTutor

# 2. 创建虚拟环境
conda create -n deeptutor python=3.11 && conda activate deeptutor

# 3. 安装 Python 依赖
pip install -e ".[server]"

# 4. 安装前端依赖
cd web && npm install && cd ..

# 5. 配置环境变量
cp .env.example .env
```

编辑 `.env` 文件，至少填写以下必填项：

```bash
# === LLM 配置（必填）===
LLM_BINDING=openai          # LLM 提供商
LLM_MODEL=gpt-4o-mini       # 模型名称
LLM_API_KEY=sk-xxx          # 你的 API Key
LLM_HOST=https://api.openai.com/v1  # API 地址

# === Embedding 配置（知识库必填）===
EMBEDDING_BINDING=openai
EMBEDDING_MODEL=text-embedding-3-large
EMBEDDING_API_KEY=sk-xxx
EMBEDDING_HOST=https://api.openai.com/v1
EMBEDDING_DIMENSION=3072
```

```bash
# 6. 启动后端（FastAPI）
python -m deeptutor.api.run_server

# 7. 启动前端（新开一个终端）
cd web && npm run dev -- -p 3782
```

| 服务 | 默认端口 |
|------|---------|
| 后端 API | 8001 |
| 前端 Web | 3782 |

打开 http://localhost:3782 开始使用。

---

### 方式三：Docker 部署

适合不想折腾本地环境、或者要部署到服务器的用户。

```bash
# 1. 克隆并配置
git clone https://github.com/HKUDS/DeepTutor.git
cd DeepTutor
cp .env.example .env
# 编辑 .env 填入 API Key

# 2a. 直接拉官方镜像（推荐）
docker compose -f docker-compose.ghcr.yml up -d

# 2b. 或从源码构建
docker compose up -d
```

指定版本（编辑 `docker-compose.ghcr.yml`）：
```yaml
image: ghcr.io/hkuds/deeptutor:1.0.0  # 或 :latest
```

远程服务器部署需要额外配置：
```bash
# 在 .env 中添加后端公网地址
NEXT_PUBLIC_API_BASE_EXTERNAL=https://your-server.com:8001
```

自定义端口：
```bash
BACKEND_PORT=9001
FRONTEND_PORT=4000
```

数据持久化目录：
| 容器路径 | 本地路径 | 内容 |
|---------|---------|------|
| /app/data/user | ./data/user | 设置、记忆、会话 |
| /app/data/knowledge_bases | ./data/knowledge_bases | 知识库文档和向量索引 |

```bash
docker compose logs -f    # 查看日志
docker compose down        # 停止
```

---

## 支持的 LLM 提供商

DeepTutor 支持几乎所有主流 LLM：

| 提供商 | Binding 值 | 默认 API 地址 |
|--------|-----------|--------------|
| OpenAI | `openai` | https://api.openai.com/v1 |
| Anthropic | `anthropic` | https://api.anthropic.com/v1 |
| DeepSeek | `deepseek` | https://api.deepseek.com |
| 通义千问 | `dashscope` | https://dashscope.aliyuncs.com/compatible-mode/v1 |
| Gemini | `gemini` | https://generativelanguage.googleapis.com/v1beta/openai/ |
| Ollama（本地）| `ollama` | http://localhost:11434/v1 |
| Groq | `groq` | https://api.groq.com/openai/v1 |
| 智谱 GLM | `zhipu` | https://open.bigmodel.cn/api/paas/v4 |
| Moonshot | `moonshot` | https://api.moonshot.ai/v1 |
| SiliconFlow | `siliconflow` | https://api.siliconflow.cn/v1 |
| OpenRouter | `openrouter` | https://openrouter.ai/api/v1 |
| MiniMax | `minimax` | https://api.minimax.io/v1 |
| 自定义兼容 | `custom` | 自行填写 |

Embedding 提供商列表相同，常用组合：
- OpenAI → `text-embedding-3-large`
- 通义千问 → `text-embedding-v3`
- Ollama → `nomic-embed-text`
- SiliconFlow → `BAAI/bge-m3`

---

## 支持的搜索引擎

| 提供商 | 配置项 | 是否需要 API Key |
|--------|-------|----------------|
| Brave | `BRAVE_API_KEY` | 免费额度可用 |
| Tavily | `TAVILY_API_KEY` | 需要 |
| Jina | `JINA_API_KEY` | 需要 |
| SearXNG | 无 | 自托管，不需要 |
| DuckDuckGo | 无 | 不需要 |
| Perplexity | `PERPLEXITY_API_KEY` | 需要 |

---

## 核心功能使用

### 1. 对话模式（Chat）

最基础的模式。支持多种工具组合：
- RAG 知识库检索
- 网络搜索
- 代码执行
- 深度推理
- 头脑风暴
- 论文搜索

每个工具可以自由开关，不需要全部启用。

### 2. 深度解题（Deep Solve）

多 Agent 协作解题：规划 → 调查 → 求解 → 验证，每一步都有精确引用。

适合解决复杂问题，不只是给出答案，而是展示完整推理过程。

### 3. 测验生成（Quiz Generation）

基于你的知识库自动生成测验题，带验证机制。用来检验学习效果。

### 4. 深度研究（Deep Research）

把一个主题拆解成子课题，并行调度多个研究 Agent（RAG + 网络 + 学术论文），最终输出带完整引用的研究报告。

### 5. 数学动画（Math Animator）

把数学概念转成可视化动画，基于 Manim 引擎。

### 6. TutorBot

不只是聊天机器人——是自主导师。每个 TutorBot 有独立的工作区、记忆、人格和技能。它会设提醒、学新技能、随着你的使用不断进化。

### 7. Co-Writer（AI 协作编辑器）

Markdown 编辑器，AI 是一等公民。选中文本后可以：
- 重写
- 扩展
- 缩短

可以结合知识库或网络搜索来辅助写作。

### 8. 引导式学习（Guided Learning）

上传学习资料 → DeepTutor 自动设计多步骤学习计划 → 每个知识点生成交互页面 → 边学边讨论。

### 9. CLI 模式（不需要 Web 前端）

```bash
pip install -e ".[cli]"

deeptutor chat                           # 交互式 REPL
deeptutor run chat "解释傅里叶变换"       # 单次对话
deeptutor run deep_solve "解 x^2 = 4"    # 多 Agent 解题
deeptutor kb create my-kb --doc textbook.pdf  # 创建知识库
```

---

## 实用配置建议

### 用最低成本跑起来

```bash
# LLM 用 DeepSeek（便宜）
LLM_BINDING=deepseek
LLM_MODEL=deepseek-chat
LLM_API_KEY=your-deepseek-key
LLM_HOST=https://api.deepseek.com

# Embedding 用 SiliconFlow（免费额度）
EMBEDDING_BINDING=siliconflow
EMBEDDING_MODEL=BAAI/bge-m3
EMBEDDING_API_KEY=your-siliconflow-key
EMBEDDING_HOST=https://api.siliconflow.cn/v1
EMBEDDING_DIMENSION=1024
```

### 完全本地运行

```bash
# 用 Ollama 跑本地模型
LLM_BINDING=ollama
LLM_MODEL=qwen2.5:7b
LLM_HOST=http://localhost:11434/v1
LLM_API_KEY=ollama

EMBEDDING_BINDING=ollama
EMBEDDING_MODEL=nomic-embed-text
EMBEDDING_HOST=http://localhost:11434/v1
EMBEDDING_DIMENSION=768
```

### 搜索用免费的

```bash
# DuckDuckGo 不需要 API Key
SEARCH_PROVIDER=duckduckgo
```

---

## 环境变量完整参考

| 变量 | 必填 | 说明 |
|------|-----|------|
| `LLM_BINDING` | ✅ | LLM 提供商 |
| `LLM_MODEL` | ✅ | 模型名称 |
| `LLM_API_KEY` | ✅ | API Key |
| `LLM_HOST` | ✅ | API 地址 |
| `EMBEDDING_BINDING` | ✅ | Embedding 提供商 |
| `EMBEDDING_MODEL` | ✅ | Embedding 模型名 |
| `EMBEDDING_API_KEY` | ✅ | Embedding API Key |
| `EMBEDDING_HOST` | ✅ | Embedding 地址 |
| `EMBEDDING_DIMENSION` | ✅ | 向量维度 |
| `SEARCH_PROVIDER` | ❌ | 搜索引擎 |
| `SEARCH_API_KEY` | ❌ | 搜索 API Key |
| `BACKEND_PORT` | ❌ | 后端端口（默认 8001） |
| `FRONTEND_PORT` | ❌ | 前端端口（默认 3782） |
| `NEXT_PUBLIC_API_BASE_EXTERNAL` | ❌ | 远程部署的后端公网地址 |
| `DISABLE_SSL_VERIFY` | ❌ | 禁用 SSL 验证（默认 false） |

---

## 常见问题

### Q: 启动报端口占用？
修改 `.env` 中的 `BACKEND_PORT` 和 `FRONTEND_PORT`。

### Q: 国内访问 OpenAI API 超时？
换成国内提供商（DeepSeek、通义千问、智谱等），或配置代理。

### Q: Docker 构建太慢？
用官方镜像（`docker-compose.ghcr.yml`），不用本地构建。

### Q: 知识库上传 PDF 失败？
确保 Embedding 配置正确，维度匹配模型输出。

---

## 项目信息

- **GitHub**: https://github.com/HKUDS/DeepTutor
- **License**: Apache-2.0
- **最新版本**: v1.0.0 (2026-04-04)
- **社区**: [Discord](https://discord.gg/eRsjPgMU4t) | [微信交流群](https://github.com/HKUDS/DeepTutor/issues/78)
- **Docker 镜像**: `ghcr.io/hkuds/deeptutor`

---

*本文基于 DeepTutor v1.0.0 编写，最后更新：2026-04-10*
