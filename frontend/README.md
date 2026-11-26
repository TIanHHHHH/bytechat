# ByteChat Web

ByteChat 的 Web 前端，基于 Vue 3、TypeScript 和 Vite 构建。它通过 JWT 调用后端 API，提供登录认证、会话式流式聊天和个人知识库管理能力。目录名沿用 `ByteChatWeb`；本文以 2026-11-11 的当前源码为准。

## 功能

- 游客可访问聊天首页；发送消息或访问受保护页面时会打开登录弹窗。
- 支持用户名密码登录、邮箱验证码注册和找回密码。
- 支持创建、搜索、重命名、删除和查看历史会话。
- 通过 `POST /api/chat/{session_id}` 接收 SSE 流式回答，并可启用 RAG、联网搜索和指定知识库文档。
- 支持上传、查看、替换和删除个人知识库文档；上传界面接受 PDF、DOCX、TXT、MD 格式。
- 请求会自动携带 Bearer Token；Token 失效时会清除本地认证状态并引导用户重新登录。

## 技术栈

- Vue 3 + TypeScript
- Vite 8
- Vue Router + Pinia
- Element Plus
- Axios + Fetch / Server-Sent Events (SSE)

## 环境要求

- Node.js `^22.18.0` 或 `>=24.12.0`（以 `package.json` 的 `engines` 为准）
- npm
- 已启动且允许此前端来源访问的 ByteChat 后端 API

## 快速开始

在仓库根目录执行：

```bash
cd ByteChatWeb
npm ci
npm run dev
```

`npm run dev` 启动后，按终端输出的本地地址访问应用。若不需要严格按锁文件安装，也可以使用 `npm install`。

## API 地址配置

开发环境配置在 [`.env.development`](.env.development)：

```dotenv
VITE_API_BASE_URL=http://localhost:8000/api
```

修改后需要重启 Vite 开发服务。项目当前没有配置 Vite 代理，因此当前端和后端不同源时，后端需要正确配置 CORS。后端现有开发配置只允许 `http://localhost:5173`；更换端口、域名或部署到生产环境时，需要同步修改后端的 CORS 白名单。

生产部署可在 CI/CD 环境注入 `VITE_API_BASE_URL`，或创建本地忽略的 `.env.production.local`：

```dotenv
VITE_API_BASE_URL=https://example.com/api
```

`VITE_` 前缀的变量会被打包到浏览器端，不能放置密钥、密码或其他敏感信息。

## 常用命令

| 命令 | 说明 |
| --- | --- |
| `npm run dev` | 启动 Vite 开发服务器 |
| `npm run build` | 先执行 Vue/TypeScript 类型检查，再构建生产包到 `dist/` |
| `npm run build-only` | 仅执行 Vite 构建 |
| `npm run preview` | 本地预览已构建的生产包 |
| `npm run type-check` | 执行 `vue-tsc --build` |
| `npm run lint` | 运行 Oxlint 与 ESLint，并自动修复可修复的问题 |
| `npm run format` | 使用 Prettier 格式化 `src/` |

> `lint` 和 `format` 都可能修改工作区文件；提交前请检查变更。

## 当前交互与状态约定

- 登录成功后的 JWT 使用 `localStorage` 键 `bytechat_access_token` 保存。Axios 请求会自动附带 Bearer Token；带 Token 的非登录请求返回 `401` 时，前端会清理认证状态并触发重新登录。
- `/chat` 可由游客访问，但发送消息、打开知识库或选择知识库文档会先打开认证弹窗。登录后，前端先创建真实会话，再跳转至 `/chat/:sessionId`。
- 聊天使用 `fetch` 发起 `POST` 请求并自行解析 SSE 的 UTF-8 数据块，而非使用 `EventSource`。前端处理 `token`、`done`、`error` 三类事件；消息以纯文本和保留换行方式展示，当前不渲染 Markdown。
- 聊天请求中未选择文档时发送 `document_ids: null`，表示可检索用户全部文档；只会把状态为 `success` 的文档放入可选范围。选中的文档以其 ID 数组发送。
- 上传失败后，文档列表仍会重新拉取，因为后端可能已经保留一条 `failed` 状态的文档记录。

## 路由与访问控制

| 路径 | 说明 | 登录要求 |
| --- | --- | --- |
| `/` | 重定向至 `/chat` | 否 |
| `/chat` | 游客聊天首页与认证入口 | 否 |
| `/chat/:sessionId` | 指定会话及其历史消息 | 是 |
| `/knowledge` | 知识库文档管理 | 是 |
| `/login`、`/register`、`/reset-password` | 兼容旧地址，重定向到带认证弹窗状态的 `/chat` | 否 |

未匹配的地址会回到 `/chat`。项目使用 HTML5 History 路由；部署到静态服务器时需要把未知路径回退到 `index.html`。

## 后端接口约定

API 基地址由 `VITE_API_BASE_URL` 决定，前端目前使用以下接口分组：

- `/auth`：登录、注册、发送邮箱验证码、重置密码、获取当前用户与登出。
- `/conversations`：会话的创建、列表、详情、重命名、删除和历史消息。
- `/chat/:sessionId`：携带 JWT 的 `POST` 请求，返回 SSE `token`、`done` 或 `error` 事件。
- `/documents`：知识库文档列表、上传、详情、替换和删除。

## 目录结构

```text
ByteChatWeb/
├── public/
│   └── favicon.ico
├── src/
│   ├── api/                 # Axios 请求封装、认证、会话、聊天和文档 API
│   ├── assets/              # 静态资源预留目录（当前没有受控资源文件）
│   ├── components/
│   │   ├── auth/            # 登录、注册、找回密码与认证入口
│   │   ├── chat/            # 会话列表、消息、输入框、RAG/联网搜索/文档选择
│   │   ├── common/          # Logo、侧边栏、用户面板、确认弹窗
│   │   └── knowledge/       # 文档列表、上传、替换与详情弹窗
│   ├── layouts/             # MainLayout（侧边栏与内容区）
│   ├── router/              # 路由定义和认证守卫
│   ├── stores/              # Pinia：认证、会话、聊天、文档状态
│   ├── styles/              # 全局、主题变量和 Element Plus 样式覆盖
│   ├── types/               # 后端接口对应的 TypeScript 类型
│   ├── utils/               # Token、SSE、日期和文件工具
│   ├── views/               # ChatView 与 KnowledgeView
│   ├── App.vue              # 根组件，挂载路由和认证入口
│   └── main.ts              # Vue、Pinia、Router、Element Plus 初始化
├── .env.development         # 开发环境 API 地址
├── env.d.ts                 # Vite 类型声明
├── index.html               # Vite HTML 入口
├── package.json             # 依赖、脚本与 Node 版本约束
├── vite.config.ts           # Vue 插件、开发工具、@ 路径别名和文件监听配置
├── eslint.config.ts         # ESLint 配置
├── tsconfig*.json           # TypeScript 配置
└── README.md
```
