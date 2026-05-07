# 💻 代码相关提示词优化

针对 AI 辅助编程任务（代码生成、调试、重构、解释、代码审查等）的提示词优化指南。

## 适用场景

- 生成特定功能的代码片段或完整项目
- 调试和修复代码错误
- 代码重构与优化
- 代码解释与文档生成
- 代码审查与安全审计
- 测试用例编写

---

## 通用提示词结构框架

一个高质量的代码提示词应包含以下要素：

```
[角色设定] + [任务描述] + [技术约束] + [输入/输出格式] + [示例] + [质量要求]
```

### 要素详解

| 要素 | 说明 | 示例 |
|------|------|------|
| **角色 (Role)** | 设定 AI 的专业角色 | `You are a senior Python developer`, `Act as a DevOps engineer` |
| **任务 (Task)** | 清晰描述要做的事情 | `Create a REST API endpoint that...`, `Refactor this function to...` |
| **技术栈 (Tech Stack)** | 语言、框架、版本等约束 | `Python 3.11`, `React 18 + TypeScript`, `PostgreSQL 15` |
| **上下文 (Context)** | 背景信息、现有代码、数据结构 | `The existing code uses FastAPI and SQLAlchemy` |
| **输入/输出 (I/O)** | 明确的输入输出格式 | `Input: JSON { "user_id": int }; Output: user profile data` |
| **示例 (Examples)** | Few-shot 示例 | `For example, given input X, the output should be Y` |
| **约束 (Constraints)** | 边界条件、性能要求、安全规范 | `Must handle edge cases`, `O(n) time complexity`, `No external dependencies` |

---

## 代码生成优化

### 基础代码生成模板

```
You are an expert [language] developer.

Task: [具体任务描述]

Requirements:
- Language: [编程语言]
- Framework: [框架名称及版本]
- Dependencies: [允许使用的库/禁止使用的库]
- Style: [编码风格/规范]
- Performance: [性能要求]

Input: [输入格式说明]
Output: [输出格式说明]

Please provide:
1. Complete code implementation
2. Brief explanation of the approach
3. Usage example
```

### 函数/方法生成模板

```
Write a [language] function that [功能描述].

Signature: [函数签名，如果有要求]
Parameters: [参数说明]
Returns: [返回值说明]

Requirements:
- [约束1]
- [约束2]

Edge cases to handle:
- [边界情况1]
- [边界情况2]

Examples:
Input: [示例输入] → Output: [示例输出]
Input: [示例输入] → Output: [示例输出]
```

### 完整项目生成模板

```
You are a senior software architect and [language] developer.

I need you to create a [project type] with the following specifications:

## Project Overview
[项目描述]

## Tech Stack
- Language: [语言]
- Framework: [框架]
- Database: [数据库]
- Infrastructure: [部署/基础设施]

## Features
- [功能1]
- [功能2]
- [功能3]

## API Design
[API 接口设计说明]

## Data Model
[数据模型说明]

## Directory Structure
请提供推荐的项目目录结构。

Please provide the complete implementation with setup instructions.
```

---

## 代码调试优化

### 调试提示词模板

```
I'm getting an error in my [language] code and need help debugging.

## Error Message
[完整的错误信息/堆栈跟踪]

## Code
```[language]
[相关代码片段]
```

## What I've Tried
[已经尝试过的解决方案]

## Expected Behavior
[期望的行为]

## Actual Behavior
[实际的行为]

Environment:
- OS: [操作系统]
- Language Version: [语言版本]
- Key Dependencies: [相关依赖版本]

Please help me:
1. Identify the root cause
2. Provide the fix
3. Explain why the error occurred
```

### 调试优化技巧

1. **提供完整的错误信息**：包括堆栈跟踪、错误代码、行号
2. **最小化复现**：提供最小可复现代码
3. **明确输入输出**：说明输入了什么，期望什么输出，实际得到什么输出
4. **注明环境信息**：OS 版本、语言版本、依赖版本
5. **非功能性要求**：性能瓶颈、内存泄漏等要提供 profiling 数据

---

## 代码审查优化

```
Please review the following [language] code for:

1. **Correctness**: Are there any bugs or logic errors?
2. **Performance**: Can any parts be optimized?
3. **Security**: Are there security vulnerabilities?
4. **Maintainability**: Is the code clean and well-structured?
5. **Best Practices**: Does it follow [language/framework] conventions?

```[language]
[代码]
```

Context: [代码的上下文/用途]
```

---

## 代码重构优化

```
Refactor the following [language] code to improve:

Priority (1 being most important):
1. [Readability / Performance / Testability / Maintainability]

```[language]
[原始代码]
```

Constraints:
- Must maintain the same public API
- Must pass existing tests
- [其他约束]

Please provide:
1. Refactored code
2. Summary of changes made
3. Why these changes improve the code
```

---

## 测试用例编写优化

```
Write comprehensive unit tests for the following [language] code.

```[language]
[代码]
```

Testing Framework: [pytest / Jest / JUnit / etc.]

Coverage Requirements:
- Normal cases: [描述正常场景]
- Edge cases: [描述边界场景]
- Error cases: [描述错误场景]

Please provide:
1. Complete test code
2. Test descriptions
3. Expected coverage metrics
```

---

## 代码解释优化

```
Please explain the following [language] code in detail:

```[language]
[代码]
```

For each section, please explain:
1. What it does
2. Why it's done this way
3. Potential improvements or concerns

Target audience: [junior developer / non-technical stakeholder / technical lead]
```

---

## AI 编程工具专项优化

### GitHub Copilot

- **写清楚注释**：Copilot 高度依赖代码注释来理解意图
- **提供类型提示**：TypeScript/Python 类型注解能显著提升生成质量
- **保持上下文连贯**：在同一个文件中连续对话
- **开放式提示**：`// implement a function that...` 比 `// calculate x` 更好

### Cursor / Windsurf

- **使用 @ 引用**：引用相关文件提供上下文
- **项目级提示**：可以利用整个代码库作为上下文
- **Composer 模式**：适合多文件修改

### Cline / Roo Code

- **角色设定**：通过 `.clinerules` 或自定义 instructions 设定 AI 角色
- **分步骤提示**：将大任务拆解为小步骤
- **提供 mcp 配置**：让 AI 能访问外部工具

---

## 提示词优化 Checklist

| 检查项 | 说明 |
|--------|------|
| ✅ **角色明确** | 是否设置了合适的 AI 角色？ |
| ✅ **技术栈清晰** | 语言、框架、版本是否指定？ |
| ✅ **上下文充分** | 提供了足够的背景信息？ |
| ✅ **输入输出明确** | 输入和期望输出是否清晰定义？ |
| ✅ **边界条件覆盖** | 是否说明了边界情况和错误处理？ |
| ✅ **示例引导** | 是否提供了 Few-shot 示例？ |
| ✅ **约束条件完整** | 性能、安全、编码规范是否提及？ |
| ✅ **问题具体化** | 是否将大问题拆分为小问题？ |

---

## 常见反模式

### ❌ 模糊描述
```
Bad: "帮我写个网站"
Good: "帮我用 React 18 + TypeScript 写一个电商网站的商品展示页面，包含商品卡片、分类筛选和搜索功能"
```

### ❌ 缺少上下文
```
Bad: "这段代码有 bug，帮我修一下"
Good: "这段 Python FastAPI 代码在处理并发请求时出现死锁，下面是代码和错误信息..."
```

### ❌ 一次性要求太多
```
Bad: "帮我写一个完整的电商系统"
Good: 分步进行：先设计数据库模型 → 再写 API → 再写前端组件
```

### ❌ 忽略约束条件
```
Bad: "实现一个排序算法"
Good: "实现一个稳定的排序算法，要求 O(n log n) 时间复杂度，O(n) 空间复杂度，用 Python 实现"
```

---

## 技术栈专项提示词技巧

### Python
```python
# 使用类型注解提示
def process_data(items: list[dict]) -> pd.DataFrame:
```

### TypeScript / JavaScript
```typescript
// 使用 interface/type 定义清楚数据结构
interface UserData {
  id: number;
  name: string;
  email: string;
}
```

### SQL
```sql
-- 指定数据库方言和版本
-- PostgreSQL 15, 需要优化索引
```

### Rust
```rust
// 指定所有权和生命周期要求
// 需要零成本抽象，no_std 环境
```
