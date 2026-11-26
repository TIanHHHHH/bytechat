# ByteChat

ByteChat 是一个面向多用户场景的 AI 聊天后端。项目以 **FastAPI** 提供 REST 与 SSE 接口，使用 **LangGraph** 编排对话、RAG 检索和可选的联网搜索；MySQL 保存业务数据，Milvus 保存向量索引，Redis 提供验证码、JWT 黑名单、限流与聊天历史缓存，本地 `bge-base-zh-v1.5` 模型用于文本向量化。

> 代码基线：2026-11-11。功能已覆盖账户、会话、流式聊天、知识库和 RAG；目前仍未提供数据库迁移、自动化测试、容器化与生产部署配置。本文以当前源码行为为准。

## 已实现的组成

- FastAPI 应用、CORS 与健康检查：`GET /health`。
- JWT Bearer 鉴权、注册、邮箱验证码、密码重置、登出黑名单及当前用户查询。
- 会话创建、查询、重命名、删除和历史消息路由。
- 基于 PDF、DOCX、TXT、Markdown 的知识库文档上传、替换、删除和元数据管理。
- `RecursiveCharacterTextSplitter` 切分、BGE Embedding、Milvus 写入和按用户/文档维度的检索设计。
- LangGraph 对话图：`START → retrieve → agent → tools → agent`。
- 智谱 GLM 对话模型，以及可选的 Tavily 联网搜索工具。
- Redis 固定窗口聊天限流，以及最近 20 条聊天历史的缓存/回源逻辑。
- SSE 流式聊天、Token 用量记录、聊天记录持久化与首轮自动标题。

## 架构

```text
Client
  │
  ├── REST / SSE
  ▼
FastAPI (`main.py`)
  ├── /api/auth          登录、注册、验证码、重置密码、登出
  ├── /api/conversations 会话与消息
  ├── /api/documents     知识库文档
  └── /api/chat          SSE 流式对话
          │
          ├── MySQL ───────── 用户、会话、消息、文档与索引元数据
          ├── Redis ───────── 验证码、JWT 黑名单、限流、聊天历史缓存
          ├── Resend ──────── 邮箱验证码发送
          └── LangGraph
                ├── RAG 检索 ─ BGE Embedding → Milvus
                ├── ChatZhipuAI（GLM）
                └── Tavily Web Search（按请求启用）
```

可在浏览器中打开 [当前运行架构图](docs/bytechat-runtime-architecture.html)：图中区分了 API 模块、服务编排、LangGraph、RAG、MySQL、Redis、Milvus、本地 BGE 和外部 AI 服务，并提供“聊天主链路”“知识库链路”“身份、验证码与缓存”三个聚焦视图。其他图表和阅读说明见 [docs/README.md](docs/README.md)。

### 交互式图集

- [运行架构总览](docs/bytechat-runtime-architecture.html)：组件分层、外部依赖和 MySQL / Redis / Milvus 的职责边界。
- [聊天请求时序](docs/bytechat-chat-request-sequence.html)：JWT 黑名单、聊天限流、历史缓存、会话校验、LangGraph、可选 RAG / Tavily、SSE 与消息持久化。
- [知识库文档索引工作流](docs/bytechat-document-index-workflow.html)：上传、原文件保存、解析、切分、BGE、Milvus、MySQL 索引状态和失败路径。

每张图均支持主题切换、缩放、连线追踪与聚焦视图；对应的 JSON 源文件与 HTML 位于同一目录。

## 技术栈

| 领域 | 当前实现 |
| --- | --- |
| Web | FastAPI、Uvicorn、SSE |
| Agent | LangChain、LangGraph |
| 大语言模型 | `ChatZhipuAI`，默认模型名为 `glm-5.3` |
| 向量模型 | 本地 `bge-base-zh-v1.5`，CUDA 可用时自动使用 GPU，否则使用 CPU |
| 向量库 | Milvus（`langchain-milvus`） |
| 关系数据库 | MySQL 8、SQLAlchemy Async、asyncmy |
| 缓存与限制 | Redis：验证码、JWT 黑名单、固定窗口限流、最近 20 条聊天历史缓存 |
| 文档解析 | PyPDF、DOCX、TXT / Markdown 加载器 |
| 搜索 | Tavily（可选） |
| 身份与邮件 | JWT、pwdlib Argon2、Resend 邮件验证码 |

## 运行前提

- Python `>= 3.11.9`。
- [uv](https://docs.astral.sh/uv/)（项目包含 `uv.lock`）。
- 一个可访问的 MySQL 8 数据库。
- 一个可访问的 Redis 实例。它承担账户验证码、登出黑名单和聊天限流；不可用会影响鉴权、验证码和限流，聊天历史缓存读取会回退到 MySQL。
- 一个可访问的 Milvus 服务。当前 `rag/vector_store.py` 使用 `config/config.yml` 中的 `milvus.uri`，默认是 `http://127.0.0.1:19530`；`storage/milvus/` 目前不会被该实现自动作为本地 Milvus 数据库使用。
- 本地模型目录 `models/bge-base-zh-v1.5/`。Embedding 初始化设置了 `local_files_only=True`，缺少模型时不会自动下载。
- 智谱 API Key；如需联网搜索，还需要 Tavily API Key；如需注册或重置密码邮件，还需要 Resend API Key。

## 本地启动

### 1. 安装依赖

```bash
uv sync
```

`pyproject.toml` 是依赖声明的来源。项目当前还直接导入了 `python-dotenv`、PyYAML、`pymilvus`、文本切分器和文档加载器相关模块；在全新环境启动前，应先确认锁文件/依赖声明覆盖这些运行时导入。

### 2. 配置环境变量

在项目根目录创建或维护 `.env`，不要提交真实凭据。`config/config.yml` 会在应用启动时解析其中的 `${VAR}` 占位符，因此即使暂时不用邮件、联网搜索等功能，下列用于配置替换的变量也应存在（可在本地填入相应的可用值）：

```dotenv
# MySQL
MYSQL_USER=
MYSQL_ROOT_PASSWORD=
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306

# Redis
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=

# Milvus
MILVUS_URI=http://127.0.0.1:19530
MILVUS_TOKEN=

# 身份、模型与外部服务、ZHIPU_API_KEY兼容替换成(DEEPSEEK_API_KEY)
JWT_SECRET_KEY=
ZHIPU_API_KEY=
RESEND_API_KEY=
TAVILY_API_KEY=

# OpenMP / Tokenizer 运行参数
OMP_NUM_THREADS=1
MKL_NUM_THREADS=1
OPENBLAS_NUM_THREADS=1
TOKENIZERS_PARALLELISM=false
```

`ZHIPU_API_KEY` 用于模型调用；`TAVILY_API_KEY` 仅在请求启用 `use_web_search` 时使用；`RESEND_API_KEY` 仅在发送验证码邮件时使用。它们仍会被配置加载器预先读取。请按实际部署补充 MySQL、Redis、Milvus 与这些外部服务的可用凭据。

任何曾写入本地文件、终端输出或版本控制历史的真实密钥，都应在对应服务中轮换。不要将 API Key、JWT 密钥、数据库密码或用户文档内容写入 README、日志或提交记录。

### 3. 调整非敏感配置

编辑 [`config/config.yml`](config/config.yml)：

```yaml
server:
  host: 0.0.0.0
  port: 8000

mysql:
  mysql_url: mysql+asyncmy://<user>:<password>@127.0.0.1:3306/byte_chat?charset=utf8mb4

redis:
  host: 127.0.0.1
  port: 6379
  db: 0
  password:

llm:
  chat_model: glm-5.3

embedding:
  embedding_model: bge-base-zh-v1.5

rag:
  chunk_size: 500
  chunk_overlap: 50
  top_k: 5

milvus:
  collection_name: byte_chat_rag
  uri: http://127.0.0.1:19530

rate_limit:
  chat:
    limit: 20
    window: 60
```

`run.py` 当前将端口固定为 `8000`；上面的 `server` 配置尚未接入启动代码。`file.max_size` 目前也尚未接入上传校验。

### 4. 初始化数据库

[`byte_chat.sql`](byte_chat.sql) 包含 `users`、`chat_sessions`、`chat_messages`、`rag_documents` 与 `rag_document_indexes` 的表结构。

> 警告：该脚本含有 `DROP TABLE IF EXISTS`。仅可导入到空的开发数据库；不要在含有需要保留数据的数据库上直接执行。

项目已提供邮箱验证码注册接口，初始化数据库后可先调用 `POST /api/auth/sendcode`（`scene=register`）并调用 `POST /api/auth/register` 创建用户。当前仍没有数据库迁移工具或默认用户创建脚本。

### 5. 启动 API

```bash
uv run uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

启动成功后可访问：

```text
GET  http://127.0.0.1:8000/health
GET  http://127.0.0.1:8000/docs
```

浏览器跨域目前只允许 `http://localhost:5173`。其他前端地址需要在 [`main.py`](main.py) 的 CORS 配置中显式加入。

## API 路由

应用在 `main.py` 中统一添加 `/api` 前缀。健康检查以及登录、注册、发送验证码和重置密码不需要令牌；其余业务路由都需要：

```http
Authorization: Bearer <access_token>
```

| 模块 | 方法与路径 | 用途 |
| --- | --- | --- |
| 健康检查 | `GET /health` | 返回服务状态 |
| 鉴权 | `POST /api/auth/login` | 用户名、密码登录并获取 JWT |
| 鉴权 | `POST /api/auth/sendcode` | 发送注册或重置密码验证码，Body：`{"email":"...","scene":"register"}` 或 `reset_password` |
| 鉴权 | `POST /api/auth/register` | 使用用户名、密码、邮箱和注册验证码创建用户，返回 `201` |
| 鉴权 | `POST /api/auth/resetpassword` | 使用邮箱、验证码和新密码重置密码 |
| 鉴权 | `GET /api/auth/me` | 获取当前用户 |
| 鉴权 | `POST /api/auth/logout` | 将当前 JWT 的哈希写入 Redis 黑名单直到过期 |
| 会话 | `POST /api/conversations` | 创建标题为“新会话”的会话 |
| 会话 | `GET /api/conversations` | 列出当前用户的会话 |
| 会话 | `GET /api/conversations/{session_id}` | 查询单个会话 |
| 会话 | `PATCH /api/conversations/{session_id}` | 修改标题，Body：`{"title": "..."}` |
| 会话 | `DELETE /api/conversations/{session_id}` | 删除会话及其级联消息，并尝试清理对应 Redis 聊天历史缓存 |
| 会话 | `GET /api/conversations/{session_id}/message` | 查询会话消息 |
| 文档 | `POST /api/documents` | multipart 上传知识库文档 |
| 文档 | `GET /api/documents` | 列出当前用户的文档 |
| 文档 | `GET /api/documents/{document_id}` | 查询文档元数据 |
| 文档 | `PUT /api/documents/{document_id}` | multipart 替换文档，替换后产生新文档 ID |
| 文档 | `DELETE /api/documents/{document_id}` | 删除索引、元数据和原文件 |
| 聊天 | `POST /api/chat/{session_id}` | 以 SSE 返回模型输出 |

聊天请求体由 `api/chat.py` 定义：

```json
{
  "message": "请总结这份资料",
  "use_rag": true,
  "use_web_search": false,
  "document_ids": [1, 2]
}
```

`document_ids` 为 `null` 时表示检索当前用户的全部知识库；传入空数组 `[]` 时不会检索任何文档。`use_rag` 和 `use_web_search` 默认均为 `false`。

## 数据与文件流

### 知识库文档

上传处理链路为：

```text
UploadFile
  → storage/files/{user_id}/<uuid>.<ext>
  → MD5 去重与 rag_documents 元数据
  → PDF / DOCX / TXT / MD 解析
  → 中文友好的 RecursiveCharacterTextSplitter
  → BGE 向量化与 Milvus 写入
  → rag_document_indexes 索引状态
```

支持的扩展名是 `.pdf`、`.docx`、`.txt`、`.md`。每个向量块会附加 `user_id`、`document_id`、`index_key` 和 `chunk_index` 元数据，以支撑按用户隔离和按文档过滤。相同用户再次上传相同 MD5 的文件时，会删除刚保存的副本并返回已有文档；替换文档会先删除旧文档，再创建新的文档 ID。

### 对话

```text
请求 → JWT 黑名单检查 → Redis 固定窗口限流 → 校验会话归属
     → Redis 历史缓存（未命中时回源 MySQL 最近 20 条）→ 保存用户消息
     → LangGraph →（可选）RAG 检索 → GLM →（可选）Tavily 工具调用
     → SSE token → 保存助手回答、Token 用量与会话时间 → 缓存回写 → SSE done
```

成功的 SSE 事件使用 `data:<JSON>\n\n`：流中发送 `{"type":"token","content":"..."}`，完成时发送 `{"type":"done","message_id":123}`；流已建立后的异常使用 `data: <JSON>\n\n` 发送 `{"type":"error","message":"..."}`。聊天接口默认按用户限制为 60 秒 20 次（由 `config/config.yml` 配置）。

## 项目结构

```text
ByteChat/
├── main.py                             # FastAPI 应用、CORS 与 /api 路由注册
├── run.py                              # Uvicorn 本地启动入口（:8000）
├── pyproject.toml                      # 项目元数据与 Python 依赖
├── uv.lock                             # uv 依赖锁定文件
├── byte_chat.sql                       # MySQL 表结构（含 DROP TABLE，仅限开发库）
├── .env                                # 本地密钥与线程变量，不应提交
│
├── api/                                # HTTP 接口层
│   ├── auth.py                         # 登录、注册、验证码、重置密码、登出与 /auth/me
│   ├── chat.py                         # /chat/{session_id} SSE 接口与 ChatRequest
│   ├── conversation.py                 # 会话创建、查询、重命名、删除、消息查询
│   ├── documents.py                    # 文档上传、列表、查询、替换、删除
│   ├── dependencies.py                 # Bearer Token、当前用户与数据库依赖
│   ├── router.py                       # 聚合子路由（当前 main.py 直接注册）
│   └── __init__.py
│
├── services/                           # 业务编排层
│   ├── auth_service.py                 # Argon2 密码校验、JWT 创建/解析与 Redis 黑名单
│   ├── chat_service.py                 # 历史缓存、消息持久化、Graph 调用、SSE 转换与自动标题
│   ├── document_service.py             # 文件、文档元数据与向量索引的协调
│   ├── email_service.py                # Resend 验证码邮件发送
│   ├── verification_service.py         # Redis 验证码与冷却时间
│   ├── title_service.py                # 首轮会话标题生成
│   └── __init__.py
│
├── agent/                              # LangGraph Agent 层
│   ├── graph.py                        # START → retrieve → agent → tools → agent
│   ├── state.py                        # AgentState、AgentContext
│   ├── nodes.py                        # RAG 检索节点与 LLM Agent 节点
│   ├── tools.py                        # Tavily 联网搜索工具
│   └── __init__.py
│
├── rag/                                # 知识库与向量检索
│   ├── vector_store.py                 # Milvus 实例与 collection 配置
│   ├── indexer.py                      # 切分、索引键、写入/删除向量与索引记录
│   ├── retriever.py                    # 按用户和文档范围的相似度检索
│   └── __init__.py
│
├── db/                                 # 关系数据访问层
│   ├── mysql.py                        # AsyncEngine、AsyncSession 工厂
│   ├── redis.py                        # Redis 异步客户端
│   ├── orm/
│   │   ├── base.py                     # SQLAlchemy Declarative Base
│   │   ├── user.py                     # users
│   │   ├── chat_seesion.py             # chat_sessions（文件名沿用现状）
│   │   ├── chat_message.py             # chat_messages
│   │   ├── rag_document.py             # rag_documents
│   │   ├── rag_document_index.py       # rag_document_indexes
│   │   └── __init__.py                 # ORM 实体导出
│   └── __init__.py
│
├── embedding/
│   └── embedding.py                    # 本地 BGE 模型、CPU/CUDA 与归一化配置
├── factory/
│   ├── model_factory.py                # ChatZhipuAI 与 Embedding 工厂
│   └── __init__.py
├── prompts/
│   ├── agent.yml                       # Agent 系统提示词
│   ├── rag.yml                         # RAG 上下文提示词
│   ├── title.yml                       # 会话标题提示词占位
│   └── web_search.yml                  # 搜索提示词占位
├── config/
│   └── config.yml                      # MySQL、Redis、LLM、RAG、Milvus、限流与文件配置
├── utils/
│   ├── config_load.py                  # YAML 配置加载
│   ├── file_handler.py                 # 文件保存、MD5、解析、删除
│   ├── logger_handler.py               # 日志配置
│   ├── chat_cache.py                   # Redis 聊天历史缓存
│   ├── rate_limiter.py                 # Redis 固定窗口限流
│   ├── path_tools.py                   # 项目根目录与绝对路径工具
│   ├── prompt_loader.py                # YAML Prompt 加载
│   └── __init__.py
├── models/
│   └── bge-base-zh-v1.5/               # 本地 SentenceTransformer 模型
├── storage/
│   ├── files/                          # 按 user_id 分目录保存上传文件
│   └── milvus/                         # 预留的本地 Milvus 存储目录
└── docs/
    ├── README.md                        # 图表导航、代码对应关系与更新约定
    ├── bytechat-runtime-architecture.html  # 当前源码对应的交互式架构图
    ├── bytechat-runtime-architecture.json  # 架构图源定义
    ├── bytechat-chat-request-sequence.html # 聊天请求时序图
    ├── bytechat-chat-request-sequence.json # 聊天时序图源定义
    ├── bytechat-document-index-workflow.html # 文档索引工作流图
    ├── bytechat-document-index-workflow.json # 文档工作流图源定义
    └── bytechat-current-architecture.*     # 早期设计图与视觉检查资料
```

## 当前状态与已知限制

以下事项仍需在投入生产或开展完整联调前处理：

1. 尚未提供自动化测试、数据库迁移、容器化或部署配置；`byte_chat.sql` 只适合空的开发数据库。
2. Redis 是鉴权黑名单、验证码和聊天限流的运行时依赖；这些场景没有降级路径。聊天历史缓存读取/写入会回退或记录告警，但仍应监控 Redis 可用性。
3. 删除会话会调用 `delete_chat_history_cache` 清理 Redis 历史缓存；缓存清理失败不会阻断会话删除，应为 Redis 异常建立监控与告警。
4. 配置加载器会预先替换 `config/config.yml` 中的环境变量；缺少任一占位符对应变量会阻止启动，即使相关业务功能尚未启用。
5. `config/config.yml` 中的 `server` 配置与 `file.max_size` 尚未接入实际启动和上传校验；端口仍由 `run.py` / Uvicorn 命令决定。
6. 替换文档使用“删除旧文档后上传新文档”的简单策略，不保留原来的 `document_id`，也没有跨 MySQL、Milvus 与文件系统的分布式事务。
7. 请在部署前替换本地数据库连接、`.env` 密钥和邮件发件人配置，并补充健康检查、指标、日志脱敏、备份与恢复策略。

建议的下一步是补齐 API/集成测试与迁移流程，然后固化部署、可观测性和恢复方案。

## 开发约定

- `api/` 只处理 HTTP、输入输出模型与鉴权依赖。
- `services/` 负责确定性业务流程和跨模块协调。
- `agent/` 承载模型调用、工具调用与状态路由。
- `rag/` 负责文档索引和检索，不处理 HTTP 或会话逻辑。
- MySQL 保存业务事实数据；Milvus 保存可重建的向量索引。
- 新增文档类型、模型或工具时，应同步补充依赖声明、配置项、错误处理和集成测试。
