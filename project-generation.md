# 🏗️ 编程项目提示词生成

针对完整编程项目（尤其是前端页面、全栈应用、微服务等）的提示词生成与优化指南。涵盖从需求描述到项目代码的完整链路。

## 适用场景

- **前端页面生成**：从设计稿/需求描述生成完整前端页面
- **全栈应用生成**：数据库 → API → 前端全链路代码
- **微服务生成**：基于特定框架的服务代码
- **组件库生成**：可复用的 UI 组件/业务组件
- **项目脚手架**：项目初始化结构与配置
- **代码迁移/重构**：跨框架/跨语言的项目迁移
- **自动化脚本**：构建、部署、测试脚本

---

## 前端页面生成

### 核心框架

一个完整的前端页面提示词应包含以下要素：

```
[页面类型] + [技术栈] + [布局结构] + [组件清单] + [交互逻辑] + [API 对接] + [视觉风格] + [质量要求]
```

### 通用前端页面模板

```
You are a senior front-end developer specializing in [framework].

## Project Context
[项目/产品的简要说明]

## Page Description
[页面的功能描述]

## Tech Stack
- Framework: [React/Vue/Angular/Svelte] + [版本]
- Language: [TypeScript/JavaScript]
- Styling: [Tailwind CSS / CSS Modules / Styled Components / SCSS]
- State Management: [Zustand / Pinia / Redux / Vuex / none]
- Routing: [React Router / Vue Router / none]
- HTTP Client: [fetch / axios / React Query / SWR / none]
- UI Library: [Ant Design / Shadcn UI / Material UI / Element Plus / none]

## Layout Structure
请在生成代码前描述页面布局结构：

```
┌─────────────────────────────────────┐
│  Header (logo, navigation, user)    │
├──────────┬──────────────────────────┤
│  Sidebar │  Main Content Area       │
│  (nav)   │  [具体内容描述]           │
│          │                          │
├──────────┴──────────────────────────┤
│  Footer                              │
└─────────────────────────────────────┘
```

## Component Tree
- `PageName.tsx` - 页面主组件
  - `HeaderSection.tsx` - 头部区域
  - `DataTable.tsx` - 数据表格
  - `FilterBar.tsx` - 筛选栏
  - `ModalForm.tsx` - 弹窗表单

## Features
- [功能点 1：具体描述]
- [功能点 2：具体描述]
- [功能点 3：具体描述]

## API Integration
- `GET /api/data` → 获取列表数据，返回格式：`{ items: [], total: number }`
- `POST /api/data` → 创建新条目，请求体：`{ name: string, ... }`
- `DELETE /api/data/:id` → 删除条目

## States to Handle
- ✅ **Loading**: 骨架屏 / 加载 spinner
- ✅ **Empty**: 空状态展示（图标 + 文案 + CTA 按钮）
- ✅ **Error**: 错误提示 + 重试按钮
- ✅ **Success**: 成功反馈（toast / 提示）
- ✅ **Edge Cases**: 超长文本截断、网络重连、并发请求

## Visual Style
- [参考风格描述，如 "极简、留白多、柔和色调"]
- Color palette: [可选：提供色值或风格关键词]
- [如果有截图或设计稿，附上说明]

## Output Requirements
- 完整的可运行代码
- 组件拆分合理，职责单一
- 响应式设计（移动端 768px / 平板 1024px / 桌面 1440px）
- 必要的类型定义
- 使用说明和目录结构
```

### 单页面组件生成模板

```
Generate a [component name] component using [framework + library].

## Component API
```typescript
interface Props {
  data: DataType[];
  loading?: boolean;
  onSelect?: (item: DataType) => void;
  // ... 其他属性
}
```

## Visual Design
[风格描述或参考链接]

## States
- Loading state: [描述加载状态]
- Empty state: [描述空状态]
- Error state: [描述错误状态]
- Normal state: [描述正常展示]

## Behavior
- [交互行为 1]
- [交互行为 2]
- [动画/过渡效果]

## Accessibility
- [无障碍要求]
- Keyboard navigation support
```

### 设计稿 → 前端代码（结合视觉模型）

```
结合视觉分析能力，从设计稿截图生成前端代码：

[此处附上设计稿截图或精确描述]

请按以下顺序生成：
1. 设计语言分析（颜色、字体、间距系统）
2. 组件层次结构（组件树）
3. 数据模型（接口类型）
4. 完整页面代码（按组件拆分文件）
5. 响应式适配方案

约束：
- 使用 [Tailwind CSS] 实现样式
- 所有颜色提取为 CSS 变量
- 组件支持 dark mode
```

---

## 全栈应用生成

### 全栈项目模板

```
You are a senior full-stack developer. Generate a complete [project type] application.

## Project Overview
[项目描述]

## Tech Stack
### Backend
- Language: [Python/Node.js/Go/Java/Rust]
- Framework: [FastAPI/Express.js/Gin/Spring Boot/Axum]
- Database: [PostgreSQL/MySQL/MongoDB/SQLite]
- ORM: [SQLAlchemy/Prisma/TypeORM/GORM]
- Auth: [JWT/OAuth/Session]

### Frontend
- Framework: [React/Vue/Angular/Svelte]
- Styling: [Tailwind/CSS Modules]
- State Management: [Zustand/Pinia/Redux]

### DevOps
- Containerization: Docker
- CI/CD: [GitHub Actions/GitLab CI]
- Deployment: [Vercel/Docker Compose/K8s]

## Architecture
```
[Frontend:Port] ⇄ [API Gateway:Port] ⇄ [Backend Service:Port] ⇄ [Database:Port]
```

## Data Model
```sql
-- 核心表结构
CREATE TABLE users (
    id UUID PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE [additional tables...];
```

## API Design
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | /api/[resource] | 列表查询 | Required |
| POST | /api/[resource] | 创建资源 | Required |
| PUT | /api/[resource]/:id | 更新资源 | Required |
| DELETE | /api/[resource]/:id | 删除资源 | Admin |

## Features to Implement
1. [Feature 1 with detailed description]
2. [Feature 2 with detailed description]
3. [Feature 3 with detailed description]

## Non-functional Requirements
- [ ] Error handling with proper status codes
- [ ] Input validation
- [ ] Logging
- [ ] Rate limiting
- [ ] Unit test coverage (>80%)
- [ ] API documentation (OpenAPI/Swagger)
- [ ] CORS configuration
- [ ] Environment-based configuration

## Directory Structure
```
project-root/
├── frontend/          # Frontend app
├── backend/           # Backend API
├── docker/            # Docker configs
├── docs/              # Documentation
└── scripts/           # Utility scripts
```

Please generate the complete project with:
1. All source code files
2. Configuration files
3. Setup/run instructions
4. README with API documentation
5. Docker setup
```

### 微服务生成模板

```
You are a software architect specializing in microservices.

Generate a [service name] microservice that handles [responsibility].

## Service Specification
- Domain: [业务领域]
- Responsibilities: [具体职责]
- Dependencies: [依赖的其他服务]

## Tech Stack
- Language: [Go / Java / Python / Node.js / Rust]
- Framework: [Gin / Spring Boot / FastAPI / Express / Actix]
- Message Queue: [Kafka / RabbitMQ / Redis Streams / NATS]
- Database: [每个微服务独立数据库]
- Service Mesh: [Istio / Linkerd / none]

## API Contract
```protobuf
// gRPC proto 或 REST API 规范
service [ServiceName] {
    rpc [Method] ([Request]) returns ([Response]);
}
```

## Communication Patterns
- [Synchronous REST/gRPC]
- [Async event-driven via message queue]
- [Event schemas]

## Observability
- Metrics: Prometheus format
- Logging: Structured JSON logging
- Tracing: OpenTelemetry
- Health check: `/health` endpoint

## Deployment
- [Docker multi-stage build]
- [Helm chart / Docker Compose]
- [Resource limits]

Generate:
1. Complete service code
2. Dockerfile
3. Configuration (dev/staging/prod)
4. Integration tests
5. Migration scripts
```

---

## 组件库生成

### UI 组件库模板

```
You are a design system engineer. Create a [component name] component 
for a design system built with [React/Vue] + TypeScript.

## Component Spec
| Prop | Type | Default | Description |
|------|------|---------|-------------|
| size | 'sm' \| 'md' \| 'lg' | 'md' | 组件尺寸 |
| variant | 'primary' \| 'secondary' \| 'ghost' | 'primary' | 视觉变体 |
| disabled | boolean | false | 禁用状态 |
| ... | ... | ... | ... |

## States
- Default
- Hover
- Active/Pressed
- Focus (keyboard focus ring)
- Disabled
- Error (if applicable)
- Loading (if applicable)

## Accessibility Requirements
- ARIA roles and attributes
- Keyboard navigation
- Screen reader support
- Focus management
- Color contrast (WCAG AA)

## Features
- [支持的功能点]
- [动画/过渡效果]
- [自定义主题]

## Code Requirements
- Written in TypeScript with strict types
- Forward ref support
- Polymorphic component support (as prop)
- Custom className merging (clsx / class-variance-authority)
- Comprehensive JSDoc comments
- Unit tests with [Testing Library / Vitest]

## Documentation
Generate Storybook stories covering:
1. All variants
2. All sizes
3. Interactive examples
4. Accessibility guidelines
```

---

## 项目脚手架生成

### 项目管理提示词

```
Create a new [project type] project with the following structure.

I need a production-ready project scaffold. Please set up:

## Initialization
1. Initialize [package manager] project
2. Configure [framework] with TypeScript
3. Set up [build tool]
4. Configure [linting/formatting tools]

## Directory Structure
```
src/
├── components/        # Reusable components
├── pages/             # Page-level components
├── hooks/             # Custom hooks
├── services/          # API services
├── utils/             # Utility functions
├── types/             # TypeScript type definitions
├── constants/         # Constants and config
├── styles/            # Global styles
└── assets/            # Static assets
```

## Configuration Files Needed
- [ ] [tool].config.ts (e.g., vite.config.ts)
- [ ] tsconfig.json with strict mode
- [ ] ESLint config
- [ ] Prettier config
- [ ] .env.example
- [ ] Dockerfile
- [ ] .dockerignore
- [ ] .gitignore
- [ ] README.md

## Setup Script
Provide a one-command setup script that:
1. Installs dependencies
2. Sets up pre-commit hooks
3. Initializes database (if applicable)
4. Creates initial migration
5. Starts dev server

Generate all files as complete, runnable code.
```

---

## 代码迁移/重构

### 框架迁移模板

```
You are a senior migration engineer. Migrate the following code from 
[source framework/language] to [target framework/language].

## Source Code
```[language]
[原始代码]
```

## Target Specification
- Framework: [target]
- Language: [target language]
- Key differences to handle: [差异点]

## Migration Requirements
- [ ] Preserve all existing functionality
- [ ] Follow [target] best practices
- [ ] Maintain the same API contract (if backend)
- [ ] Update tests for the new framework
- [ ] Performance must not degrade

## Migration Strategy
Instead of line-by-line translation, please:
1. Analyze the source code's purpose and logic
2. Redesign the architecture using [target] patterns
3. Rewrite using idiomatic [target] code
4. Highlight the key architectural changes

Provide:
1. Migration plan
2. Complete new code
3. Comparison of old vs new approach
4. Migration guide for similar files
```

---

## AI 编程工具环境下的项目提示词优化

### Cursor / Windsurf 项目级提示词

```
@[相关文件] @[相关文件]

I need to implement [feature] in this project.

## Context
- This is a [project type] project
- The relevant existing code is in @[files]
- Current behavior: [描述当前行为]
- Desired behavior: [描述期望行为]

## Implementation Plan
1. [Step 1]
2. [Step 2]
3. [Step 3]

## Considerations
- Follow the existing patterns in the codebase
- Use existing utility functions where possible
- Add tests for new functionality
- Ensure backwards compatibility
```

### Roo Code / Cline 多步骤项目提示词

```
## Mission
[项目总体目标]

## Step 1: [第一步]
[具体指令]

## Step 2: [第二步]
[具体指令]

## Step 3: [第三步]
[具体指令]

## Constraints
- [约束条件]
- [边界条件]

## Quality Checks
- [验收标准 1]
- [验收标准 2]
```

### 前端页面生成的 Checklist

```
生成前端页面时请确保覆盖以下检查项：

### 功能完整性
- [ ] 所有 UI 元素可渲染
- [ ] 交互逻辑完整（点击、输入、提交等）
- [ ] API 调用正确（请求/响应/错误处理）
- [ ] 表单验证（类型、长度、必填）
- [ ] 路由跳转正确

### 体验优化
- [ ] 加载状态（骨架屏 / spinner）
- [ ] 空状态展示
- [ ] 错误状态（提示 + 重试）
- [ ] 成功反馈（toast / 跳转）
- [ ] 防抖/节流（搜索、提交）
- [ ] 无限滚动 / 分页

### 代码质量
- [ ] TypeScript 类型完整
- [ ] 可复用组件提取
- [ ] 自定义 hooks 封装（逻辑复用）
- [ ] 错误边界 (Error Boundary)
- [ ] 性能优化（memo、虚拟列表等）

### 样式与响应式
- [ ] 移动端（< 768px）
- [ ] 平板（768px - 1024px）
- [ ] 桌面（> 1024px）
- [ ] 暗黑模式（如有要求）
- [ ] 动画过渡自然

### 可访问性
- [ ] 语义化 HTML 标签
- [ ] ARIA 标签
- [ ] 键盘导航支持
- [ ] 焦点管理
- [ ] 颜色对比度达标
```

---

## 常见反模式

### ❌ 需求过于抽象
```
Bad: "帮我做一个管理后台"
Good: "帮我生成一个用户管理页面，包含用户列表（表格）、新增用户（弹窗表单）、编辑、删除、搜索筛选功能，使用 React + Ant Design + TypeScript"
```

### ❌ 忽略非功能性需求
```
Bad: "生成这个页面"
Good: "生成这个页面，需要处理加载、空状态、错误状态、响应式布局"
```

### ❌ 不指定技术栈
```
Bad: "做个登录页面"
Good: "做个登录页面，使用 React 18 + TypeScript + Tailwind CSS + React Hook Form + Zod 验证"
```

### ❌ 一次性要求过多功能
```
Bad: "帮我做一个完整的电商系统"
Good: 分阶段：先生成商品列表页 → 再生成商品详情 → 购物车 → 结算页面
```

### ❌ 不与已有代码关联
```
Bad: "添加一个用户详情页面"（没有上下文）
Good: "基于现有项目结构，在 /pages/users 下添加用户详情页，复用现有的 UserService 和 Table 组件"
```

---

## 技术栈专项模板

### React + TypeScript + Tailwind CSS

```
Generate a [component/page] using React 18 + TypeScript + Tailwind CSS.

Requirements:
- Use functional components with hooks
- Props interface defined at the top
- Tailwind CSS for all styling (no inline styles)
- Responsive design with mobile-first approach
- Dark mode support via `dark:` prefix
- Framer Motion for animations (if needed)
- React Query for server state (if API calls needed)
```

### Vue 3 + Composition API

```
Generate a [component/page] using Vue 3 Composition API + TypeScript.

Requirements:
- `<script setup lang="ts">` syntax
- `defineProps` / `defineEmits` for component API
- Composition functions for logic reuse
- `<style scoped>` with CSS variables
- VueUse utilities for common patterns
- Pinia stores for shared state
```

### Next.js App Router

```
Generate a [page/component] using Next.js 14+ App Router.

Requirements:
- Server Component by default (use 'use client' only when needed)
- Route handlers for API endpoints (app/api/)
- React Server Components for data fetching
- Loading UI (loading.tsx)
- Error handling (error.tsx)
- Metadata API for SEO
- Image optimization with next/image
```

---

## 参考资源

- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app) - React + TypeScript 类型指南
- [Tailwind CSS Documentation](https://tailwindcss.com/docs) - Tailwind CSS 文档
- [Shadcn UI](https://ui.shadcn.com) - 组件参考
- [Vue 3 TypeScript Guide](https://vuejs.org/guide/typescript/overview) - Vue 3 + TypeScript
- [Next.js Documentation](https://nextjs.org/docs) - Next.js 文档
- [Atomic Design Methodology](https://atomicdesign.bradfrost.com) - 组件设计方法论
