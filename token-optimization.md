# ⚡ Token 使用优化

针对大语言模型提示词的 Token 消耗优化指南，在保持输出质量的前提下，最大化每一 Token 的价值。涵盖上下文压缩、结构化复用、预算控制等策略。

## 适用场景

- **长对话优化**：减少多轮对话的 Token 累积消耗
- **大型代码库上下文**：在有限上下文中传递最大价值信息
- **API 成本控制**：降低商业 API 调用费用（如 GPT-4、Claude 等高成本模型）
- **上下文窗口限制**：在模型上下文窗口内塞入更多有效信息
- **RAG 系统优化**：优化检索到的文档片段，减少 Token 浪费
- **Agent 系统提示优化**：为长期运行的 Agent 优化系统提示词

---

## Token 基础认知

### Token 消耗公式

```
总 Token 消耗 = 系统提示词 Token + 用户输入 Token + 模型输出 Token

成本估算：
- GPT-4o: ~$2.50/1M input tokens, ~$10.00/1M output tokens
- Claude 3.5 Sonnet: ~$3.00/1M input tokens, ~$15.00/1M output tokens
- DeepSeek-V3: ~$0.27/1M input tokens, ~$1.10/1M output tokens
```

> 💡 **关键 insight**：系统提示词（System Prompt）在每个会话中只加载一次，但用户输入（历史消息）会持续累积。

### Token 计价参考

| 内容类型 | 平均 Token 数 | 说明 |
|----------|---------------|------|
| 1 个英文单词 | ~1.3 tokens | "Hello world" ≈ 2 tokens |
| 1 个中文字 | ~2-3 tokens | "你好" ≈ 3-5 tokens |
| 1 页英文文本 | ~300-500 tokens | A4 纸大小 |
| 1 页中文文本 | ~600-900 tokens | A4 纸大小 |
| 10 行代码 | ~80-150 tokens | 取决于语言和注释密度 |
| 1 张图片 (低分辨率) | ~85 tokens | GPT-4o 等视觉模型 |
| 1 张图片 (高分辨率) | ~170-340 tokens | 细节丰富的图片 |

---

## 提示词压缩策略

### 1. 信息密度优化

| 策略 | 说明 | 示例 |
|------|------|------|
| **去除冗余词** | 删除不必要的修饰语和重复 | ❌ `Please kindly help me to...` → ✅ `Do:` |
| **使用缩写** | 常见术语使用缩写 | `User Interface` → `UI`, `Application Programming Interface` → `API` |
| **合并同类项** | 将多个要求合并为列表 | 段落式描述 → 精简的列表 |
| **省略无关上下文** | 只提供与当前任务直接相关的信息 | 移除项目历史中无关的部分 |
| **使用标记语言** | 用符号代替自然语言描述 | `Output as JSON` 比 `Please provide the output in JSON format` 更省 |

### 2. 结构化压缩

**❌ 低效版本（~120 tokens）**：
```
I would like you to help me analyze this data. The data is about user behavior 
on our website. Please look at the data and tell me what you find interesting 
about it. I'm particularly interested in any patterns you can identify. 
Also, please format your response as a report.
```

**✅ 高效版本（~50 tokens）**：
```
Analyze this user behavior data:
- Find interesting patterns
- Output as report format
```

**节省：~58% 的输入 Token**

### 3. 指令浓缩技巧

```
简洁指令 ≈ 清晰指令 + 更少 Token

"Write a function"                      → 4 tokens
"Please write a function for me"        → 7 tokens (+75%)
"Implement a function to calculate..."  → 5 tokens

"Provide a detailed explanation of..."  → 7 tokens
"Explain..."                            → 2 tokens (-71%)
```

**关键原则**：使用**祈使句**（Do this）、**关键词**（Task:）比完整句子更省 Token。

---

## 上下文窗口管理

### 上下文预算分配

| 模型 | 典型上下文窗口 | 推荐分配策略 |
|------|---------------|-------------|
| GPT-4o | 128K tokens | 系统提示 ≤ 2K，用户输入 ≤ 116K，输出保留 10K |
| Claude 3.5 Sonnet | 200K tokens | 系统提示 ≤ 3K，用户输入 ≤ 185K，输出保留 12K |
| DeepSeek-V3 | 64K tokens | 系统提示 ≤ 1.5K，用户输入 ≤ 57K，输出保留 5.5K |
| Gemini Pro | 128K tokens | 系统提示 ≤ 2K，用户输入 ≤ 116K，输出保留 10K |

### 上下文压缩策略

#### 策略 1：摘要压缩（适用于多轮对话）

```
每 N 轮对话后，将历史对话压缩为摘要：

Original (10 rounds, ~8K tokens):
[User] What's the weather in Tokyo?
[AI] It's 22°C and sunny...
[User] How about Seoul?
[AI] 18°C with light rain...
...

Compressed (~200 tokens):
Previous conversation summary:
- User asked about weather in multiple cities
- Topics covered: Tokyo (22°C, sunny), Seoul (18°C, rain), Shanghai (25°C, cloudy)
- User was planning a trip, asked about best time to visit
- Key decision criteria: prefers warm, non-rainy weather
```

#### 策略 2：分层上下文（适用于 Agent 系统）

```
将系统提示词分层组织，模型按需关注不同层级：

Layer 1: Core Identity (~200 tokens) - 始终加载
[AI 的核心身份和不可变行为规则]

Layer 2: Task Context (~400 tokens) - 每次任务加载
[当前任务的特定上下文和工具说明]

Layer 3: Knowledge Base (~1K+ tokens) - 按需加载
[领域知识、参考文档 - 仅在需要时通过 RAG 注入]
```

#### 策略 3：滑动窗口（适用于长文档处理）

```
处理超长文档时分段处理：

Window 1 (first 8K tokens):
- 阅读文档开头部分
- 提取关键信息

Window 2 (next 8K tokens):
- 阅读中间部分
- 提取关键信息

Window 3 (last 8K tokens):
- 阅读结尾部分
- 提取关键信息

Final (combine summaries):
- 基于三段摘要，生成完整分析
```

---

## 系统提示词 Token 优化

### 系统提示词瘦身

系统提示词在每个会话中都是固定开销，精简它可以显著降低每次对话的基础成本。

**❌ 冗余的系统提示词（~800 tokens）**：
```
You are a helpful AI assistant. Your name is Claude. You were created by 
Anthropic. You are running on their latest model. You should be helpful, 
harmless, and honest. When answering questions, please think carefully 
and provide accurate information. If you don't know something, say so 
instead of making things up. You should format your responses nicely.
```

**✅ 精简的系统提示词（~150 tokens）**：
```
You are Claude (Anthropic). Core rules:
- Be helpful, harmless, honest
- Don't fabricate, say "I don't know"
- Use markdown formatting
```

**节省：~81% 的系统提示 Token**

### 系统提示词压缩模板

```
# System Prompt Compressor

Original: [原始系统提示词]
Target: [目标 Token 预算，如 500 tokens]

请按以下步骤压缩：

## 1. 识别核心指令
[列出不可省略的核心行为规则]

## 2. 合并同类规则
[将相似规则合并为一条]

## 3. 删除冗余表达
[删除礼貌用语、重复说明、无关背景]

## 4. 精简表述
[将长句改为短句/关键词]

## 5. 输出压缩版本
[压缩后的系统提示词]

## Result
- 原始 Token 数: [N]
- 压缩后 Token 数: [M]
- 压缩率: [X]%
- 语义保留度评估: [高/中/低]
```

### 模块化系统提示词设计

```
## 核心模块（始终加载，~150 tokens）
[CORE_MODULE.md]
核心身份和不可变规则

## 工具模块（按需附加，~200 tokens/tool）
[TOOL_MODULE_search.md]
[TOOL_MODULE_code.md]

## 知识模块（RAG 注入，~300-500 tokens）
[KNOWLEDGE_MODULE.md]

## 任务模块（临时注入，~100-200 tokens）
[TASK_MODULE.md]

运行时组合：
全功能 Agent:   CORE + TOOLS(3) + KNOWLEDGE + TASK ≈ 1.2K tokens
简单问答模式:   CORE + TASK ≈ 350 tokens
代码模式:       CORE + TOOLS(code) ≈ 400 tokens
```

---

## 代码提示词 Token 优化

### 代码放入策略

| 策略 | Token 消耗 | 适合场景 |
|------|-----------|----------|
| **完整文件** | 100% | 小文件 (< 50 行) |
| **按函数提取** | 20-40% | 大文件 (> 200 行) |
| **按行号引用** | 0% (外部) | Cursor/Windsurf 等支持 @ 引用 |
| **接口/类型签名** | 5-15% | 只需要理解 API 接口 |
| **伪代码/摘要** | 10-25% | 只需要逻辑理解 |

### 代码上下文压缩模板

```
你有一段很大的代码库上下文需要传递给 AI，请按以下模板压缩：

## Original Code
```[language]
[原始代码]
```

## Compressed Version
请提供压缩版本，包含：
1. **类型定义**（必须保留）
2. **函数签名**（保留参数和返回类型）
3. **核心逻辑伪代码**（关键算法流程）
4. **依赖关系**（导入的外部模块）

```[language]
// Target compressed: [N] lines / [N] tokens
[压缩后的代码]
```
```

### 代码差异（Diff）提交模板

```
提交代码变更时，只传递差异而非完整文件：

## 变更描述
[修改的功能说明]

## Diff（只包含变更部分，而非完整文件）
```diff
+ 新增的代码
- 删除的代码
  未变更的上下文（2-3 行）
```

## 影响范围
- 修改的文件: [文件名]
- 影响的函数: [函数名]
- 是否涉及 API 变更: [是/否]
```

---

## RAG 系统 Token 优化

### 检索结果压缩

```
RAG 检索到的文档块通常包含大量冗余信息，按以下流程压缩：

## 原始检索结果（~2K tokens）
[检索到的完整文档块]

## 压缩流程
1. 去除无关段落（与查询不直接相关的内容）
2. 保留关键事实（数字、结论、定义）
3. 精简列举（保留前 3-5 个关键项）
4. 格式归一化（统一为简洁结构）

## 压缩结果（~500 tokens）
[压缩后的精简版本，仅保留与查询直接相关的信息]
```

### 文档分块策略

```
Chunk Strategy: Optimize for information density

## Chunk Size Recommendations
| 文档类型 | 推荐块大小 | 重叠量 | 说明 |
|----------|-----------|--------|------|
| API 文档 | 200-300 tokens | 0 | 每个 endpoint 独立成块 |
| 技术博客 | 400-600 tokens | 50 tokens | 按段落/标题分割 |
| 代码库 | 100-200 tokens | 20 tokens | 按函数/方法分割 |
| 法律文档 | 500-800 tokens | 100 tokens | 按条款分割 |
| 对话历史 | 300-500 tokens | 0 | 按轮次分割 |

## 分块策略
- **语义分块**：按文档的自然语义边界分割（段落、章节），优于固定大小分块
- **信息密度评估**：对每个块评估信息密度，低密度块标记为可删除
- **优先级标记**：为块标记优先级（high/medium/low），上下文不足时优先保留 high
```

### 上下文窗口溢出处理

```
当对话上下文超出模型限制时：

## 溢出检测
- 监控当前 Token 数接近限制的 80%
- 触发溢出处理流程

## 优先级保留策略
1. [P0] 系统提示词 (不可压缩)
2. [P1] 当前任务相关的最后 N 轮对话
3. [P2] 关键上下文片段（如用户提供的代码/数据）
4. [P3] 历史摘要（压缩后的早期对话）
5. [P4] 较早期的对话（可删除）

## 压缩动作
1. 将 P3 及之前的完整对话替换为摘要
2. 如果仍超出，将 P2 压缩为关键信息摘要
3. 如果仍超出，删除 P4 内容
```

---

## 视觉 Token 优化

### 图片输入优化

视觉模型处理的图片也会消耗 Token，合理优化可以显著降低成本。

| 策略 | Token 节省 | 适用场景 |
|------|-----------|----------|
| **降低分辨率** | 50-75% | 只需要理解布局/结构 |
| **裁剪无关区域** | 20-60% | 去除多余边框、空白区域 |
| **转换为描述** | 90-99% | 简单的图表/界面 |
| **压缩为缩略图** | 60-80% | 需要大致理解内容 |
| **分区域处理** | 40-60% | 超大图/复杂设计稿 |

### 图片压缩提示词模板

```
You are processing an image for analysis. To optimize token usage:

## If the image is for layout/structure understanding only:
- Use low resolution
- Focus on: component positions, layout grid, visual hierarchy
- Ignore: fine textures, gradients, minor decorative elements

## If the image is a screenshot of code/text:
- Crop to only the relevant portion
- Use medium resolution
- Extract text content as alternative (usually fewer tokens)

## If the image is a design mockup:
- Crop to individual component screenshots
- Analyze one component at a time
- Use high resolution only for pixel-precision tasks
```

---

## 批量处理优化

### 批处理模板

```
批量处理多个独立项目时，合并提示词以减少系统提示词重复加载：

## 合并前（每个项目单独处理）：
Project 1: [System Prompt 1K] + [User Input 2K] + [Output 1K] = 4K tokens/次
Project 2: [System Prompt 1K] + [User Input 2K] + [Output 1K] = 4K tokens/次
Project 3: [System Prompt 1K] + [User Input 2K] + [Output 1K] = 4K tokens/次
Total: 12K tokens

## 合并后（批量处理）：
[System Prompt 1K] + [Project 1 Input 2K] + [Project 2 Input 2K] + [Project 3 Input 2K] + [Output 3K] = 10K tokens
节省: ~17%
```

### 批量处理提示词模板

```
Batch process the following [N] items using the same instructions.

## Instructions (loaded once)
[统一的处理指令，适用于所有项目]

## Items to Process
### Item 1/3
[项目 1 的数据]

### Item 2/3
[项目 2 的数据]

### Item 3/3
[项目 3 的数据]

## Output
For each item, provide the result in the same order.
Use "### Item N/N" header to separate outputs.
```

---

## Token 审计与优化工具

### Token 估算模板

```
## Token 估算工具

请按以下格式分析我的提示词 Token 消耗：

### 提示词
```[text]
[你的提示词]
```

### Token 分析
| 部分 | 估计 Token 数 | 优化建议 |
|------|--------------|----------|
| 系统提示词 | [N] | [建议] |
| 用户输入 | [N] | [建议] |
| 预计输出 | [N] | [建议] |
| **总计** | **[N]** | - |

### 优化方案
1. [优化措施 1: 预计节省 X tokens]
2. [优化措施 2: 预计节省 Y tokens]
3. [优化措施 3: 预计节省 Z tokens]
```

### 优化前后的对比模板

```
## Token 优化分析

| 维度 | 优化前 | 优化后 | 节省 |
|------|--------|--------|------|
| 系统提示词 | 800 tokens | 200 tokens | 75% |
| 用户输入 | 2,000 tokens | 1,200 tokens | 40% |
| 预计输出 | 500 tokens | 500 tokens | 0% |
| **总计** | **3,300 tokens** | **1,900 tokens** | **42%** |
| **成本** | ~$0.0083 | ~$0.0048 | **$0.0035/次** |

> 按每天 100 次调用计算，每月节省约 $10.5
```

---

## Token 优化 Checklist

| 检查项 | 说明 | 优先级 |
|--------|------|--------|
| ✅ **系统提示词精简** | 删除冗余表述，保留核心指令 | 🔴 高 |
| ✅ **模块化设计** | 将系统提示词分层，按需加载 | 🔴 高 |
| ✅ **代码只传必要部分** | 按函数/类型提取，不传完整文件 | 🔴 高 |
| ✅ **使用缩写和关键词** | 用祈使句替代完整句子 | 🟡 中 |
| ✅ **历史对话压缩** | 定期将旧对话压缩为摘要 | 🟡 中 |
| ✅ **图片降分辨率** | 根据任务需求调整图片精度 | 🟡 中 |
| ✅ **批量处理** | 合并独立任务，共享系统提示词 | 🟡 中 |
| ✅ **RAG 结果精简** | 只保留与查询直接相关的段落 | 🟡 中 |
| ✅ **移除冗余示例** | 保留最相关的 1-2 个示例即可 | 🟢 低 |
| ✅ **使用结构化模板** | 用列表/JSON 替代散文式描述 | 🟢 低 |

---

## 各模型 Token 优化要点

### Claude (Anthropic)
- 系统提示词优先放在开头
- 长上下文时，将最重要的内容放在提示词的开头和结尾（首尾效应）
- 使用 XML 标签 (`<task>`, `<context>`) 而非 JSON
- 在 System Prompt 中使用 `You are...` 格式而非 `Act as...`

### GPT-4o (OpenAI)
- 对 JSON 格式响应优化效果最好
- System/User/Assistant 角色分工明确有助于上下文理解
- 图片 Token 计算透明，支持 `detail: "low"` 减少 Token

### DeepSeek
- 对结构化提示词反应良好
- 中文语境下性价比最优，适合大量中文内容的场景
- 无需过于精简，模型对长上下文理解力强

### Gemini
- 对自然语言描述反应良好
- 多模态能力强，适合图片+文本的混合提示
- 对代码类任务也可使用自然语言描述

---

## 参考资源

- [OpenAI Tokenizer](https://platform.openai.com/tokenizer) - Token 计数工具
- [Anthropic Token Count](https://docs.anthropic.com/en/docs/build-with-claude/token-counting) - Claude Token 计算
- [tiktoken](https://github.com/openai/tiktoken) - OpenAI 开源 Tokenizer
- [LangChain Callback Token Tracking](https://python.langchain.com/docs/modules/model_io/llms/token_usage_tracking) - Token 追踪
- [OpenRouter Cost Calculator](https://openrouter.ai/models) - 多模型成本对比
