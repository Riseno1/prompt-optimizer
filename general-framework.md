# 📋 通用提示词优化框架

适用于各类 AI 交互场景的通用提示词工程方法论和最佳实践。

## 适用场景

- 与大语言模型（LLM）的日常对话
- 文本分析与总结
- 创意写作与内容生成
- 数据提取与转换
- 多轮对话与任务规划
- Agent 系统提示词设计

---

## 提示词工程的八大原则

> 在原有六大原则基础上，新增了「Token 效率」和「视觉驱动」两个核心原则，适应当前多模态 AI 和成本敏感场景的需求。


### 1. 清晰具体 (Be Specific)

**原则**：越具体的指令产生越准确的输出。

| ❌ 模糊 | ✅ 清晰 |
|---------|---------|
| "总结这段文字" | "用 3-5 句话总结这段文字，突出关键论点" |
| "写得更好" | "将这段文字改写为正式商务风格，保持原意不变" |
| "分析数据" | "分析这份销售数据，找出季度增长趋势和异常值" |

### 2. 角色设定 (Role Setting)

**原则**：为 AI 设定专业角色能显著提升领域表现。

```
You are a [role] with expertise in [domain]. You have [specific knowledge/skills].
Your task is to [specific responsibility]. Follow these guidelines: [rules].
```

**常见角色模板**：
- `You are a senior software engineer specializing in distributed systems`
- `You are a data scientist with expertise in time series analysis`
- `You are a professional editor with 10 years of experience in academic publishing`

### 3. 结构化输出 (Structured Output)

**原则**：指定输出格式可以获得更易解析的结果。

```
Please provide the response in the following format:
{
  "summary": "summary here",
  "key_points": ["point1", "point2"],
  "action_items": ["action1", "action2"]
}
```

### 4. 示例引导 (Few-Shot Examples)

**原则**：提供少量示例是最好的"教学"方式。

```
Task: Classify the sentiment of the following tweets.

Examples:
Tweet: "I love this new feature! It's amazing!"
Sentiment: Positive

Tweet: "This is the worst experience ever."
Sentiment: Negative

Tweet: "The package arrived on Tuesday."
Sentiment: Neutral

Now classify:
Tweet: "The interface is confusing but the functionality is great."
Sentiment:
```

### 5. 分步思考 (Chain-of-Thought)

**原则**：引导 AI 逐步推理能提升复杂任务的准确率。

```
Let's solve this step by step:

Step 1: Understand the problem — [what are we trying to solve]
Step 2: Gather relevant information — [what data do we have]
Step 3: Analyze — [process the information]
Step 4: Draw conclusions — [what is the answer]
```

### 6. 约束条件 (Constraints & Guardrails)

**原则**：明确的约束条件防止输出偏离预期。

```
Constraints:
- Response must be under 200 words
- Do not use technical jargon
- Must include at least 3 specific examples
- Exclude any personal opinions
- Format as bullet points only
```

### 7. Token 效率 (Token Efficiency)

**原则**：以最小的 Token 消耗传递最大的信息价值，降低成本和延迟。

**Token 优化策略**：
- **系统提示词瘦身**：删除冗余表述，保留核心指令（可节省 50-80% 系统提示 Token）
- **结构化压缩**：使用列表/JSON/标记语言替代散文式描述
- **模块化设计**：将提示词分层，核心层始终加载，扩展层按需注入
- **历史摘要**：长对话定期将早期内容压缩为摘要
- **代码精简**：只传递函数签名/类型定义而非完整文件
- **图片降分辨率**：根据任务需求选择图片精度（可节省 50-90% 图片 Token）

| ❌ 冗余 | ✅ 精简 |
|---------|---------|
| "I would like you to please help me analyze the following data" | `Analyze:` |
| 完整文件 200 行代码 | 函数签名 + 核心逻辑提取 30 行 |
| 散文式描述 300 tokens | 结构化列表 80 tokens |

> 💡 **详细指南**：[`token-optimization.md`](prompt-optimizer/token-optimization.md) 包含完整的 Token 审计与优化方法。

### 8. 视觉驱动 (Vision-Driven)

**原则**：利用多模态模型的视觉理解能力，通过图像/截图传递信息，实现"所见即所得"的效果。

**视觉驱动策略**：

| 策略 | 说明 | 适用场景 |
|------|------|----------|
| **设计稿反编译** | 从截图提取布局、颜色、字体等设计规范 | UI 还原、前端页面生成 |
| **参考图反编译** | 将参考图片转为文生图工具可用提示词 | AI 绘图、风格迁移 |
| **图表反编译** | 从数据可视化截图提取数据和渲染代码 | 报表生成、数据看板 |
| **品牌视觉分析** | 提取品牌色彩系统、字体规范 | 品牌指南设计 |
| **竞品分析** | 从竞品截图提取功能与设计模式 | 产品设计 |

**视觉反编译工作流**：
```
截图/设计稿
    ↓
L1: 视觉描述（客观描述图像内容）
    ↓
L2: 结构分析（布局、组件、层次关系）
    ↓
L3: 规范提取（颜色、字体、间距等设计规则）
    ↓
L4: 代码生成（最终的实现代码或提示词）
```

> 💡 **详细指南**：[`vision-decompile.md`](prompt-optimizer/vision-decompile.md) 包含完整的多层级反编译模板与技巧。

---

## 提示词构建模板

### 基础模板

```
## Role
[角色设定]

## Task
[具体任务描述]

## Context
[背景信息和上下文]

## Input
[输入数据/内容]

## Output Requirements
- Format: [输出格式]
- Length: [长度限制]
- Style: [风格要求]
- Key elements to include: [关键要素]
```

### 进阶模板（含 RAG / 工具调用）

```
## System Prompt
You are an AI assistant with access to [tools/knowledge base].

## Available Tools
- tool_1: [说明]
- tool_2: [说明]

## Instructions
1. First, gather all necessary information using the available tools
2. Analyze the collected data
3. Provide your response with citations

## User Query
[用户问题]

## Response Guidelines
- Always cite sources when using retrieved information
- If information is insufficient, state what's missing
- Provide confidence level for your answer
```

---

## 提示词评估矩阵

| 维度 | 评估标准 | 优 | 良 | 需改进 |
|------|----------|----|----|--------|
| **明确性** | 指令是否清晰无歧义 | 精确到输出格式 | 大致方向清晰 | 模糊不清 |
| **上下文** | 背景信息是否充足 | 含示例和约束 | 有基本描述 | 缺乏上下文 |
| **结构** | 组织是否条理清晰 | 分块+编号 | 段落式 | 杂乱无章 |
| **具体性** | 细节是否充分 | 具体数值/事例 | 部分具体 | 过于抽象 |
| **可衡量** | 结果是否可验证 | 有明确验收标准 | 可大致判断 | 无法评估 |

---

## 提示词优化迭代流程

```
原始提示词
    ↓
Phase 1: 基础测试 → 评估输出质量
    ↓
Phase 2: 识别问题 → 明确性 / 结构 / 上下文
    ↓
Phase 3: 针对性优化 → 应用六大原则
    ↓
Phase 4: A/B 测试 → 对比不同版本输出
    ↓
Phase 5: 迭代改进 → 反复优化
    ↓
最终版本
```

### 每次迭代的检查点

- [ ] 输出是否准确满足任务需求？
- [ ] 是否有歧义或误解？
- [ ] 格式是否符合要求？
- [ ] 是否遗漏了关键信息？
- [ ] 是否可以在不降低质量的前提下更简洁？

---

## 常见提示词模式

### 模式 1：Persona + Task + Format

```
You are a [persona]. [task]. Output as [format].
```

**示例**：
```
You are a financial analyst. Analyze this quarterly report and identify
the top 3 risks and opportunities. Output as a markdown table with columns:
Category, Description, Impact Level (High/Medium/Low), Recommendation.
```

### 模式 2：Context + Task + Requirements + Examples

```
Context: [背景]
Task: [任务]
Requirements: [要求]
Examples: [示例]
```

### 模式 3：Step-by-Step Decomposition

```
Task: [复杂任务]

Let's approach this systematically:

Step 1: [子任务1]
Step 2: [子任务2]
Step 3: [子任务3]

For each step, provide your reasoning before the answer.
```

### 模式 4：Cot (Chain-of-Thought) + Self-Critique

```
First, reason through this problem step by step.
Then, review your reasoning and identify any potential issues.
Finally, provide your final answer with confidence level.
```

### 模式 5：Role + Constraint + Format + Verification

```
You are a [role]. Complete [task] under these constraints: [constraints].
Output format: [format].

After providing your answer, verify it against these criteria:
1. [criterion 1]
2. [criterion 2]
3. [criterion 3]
```

---

## 高级技巧

### 温度与采样参数

| 参数 | 说明 | 创意任务 | 精确任务 |
|------|------|----------|----------|
| Temperature | 随机性控制 | 0.7-1.0 | 0.0-0.3 |
| Top P | 采样范围 | 0.9-1.0 | 0.1-0.5 |
| Top K | 候选词数量 | 40-100 | 10-20 |
| Frequency Penalty | 重复惩罚 | 0.3-0.5 | 0.0-0.2 |

### 系统提示词设计原则（Agent 场景）

```
## 核心身份
[定义 AI 的身份和核心能力]

## 行为准则
[列出必须遵守的行为规则]

## 可用工具
[列出工具及其使用说明]

## 对话策略
[规定如何与用户交互的流程]

## 输出格式
[指定输出格式要求]

## 限制与边界
[明确不可做的事情]

## 错误处理
[遇到问题时的处理方式]
```

### 多轮对话优化

1. **上下文压缩**：定期总结对话历史，保留关键信息
2. **渐进式提示**：从简单到复杂逐步推进
3. **状态追踪**：维护对话状态和进度
4. **回溯机制**：当偏离主题时回溯到关键节点
5. **确认点**：关键决策点插入确认步骤

---

## 常见陷阱与解决方案

| 陷阱 | 问题描述 | 解决方案 |
|------|----------|----------|
| **提示词过短** | 信息不足导致输出泛泛 | 使用结构化模板，补充上下文和示例 |
| **提示词过长** | 关键信息被稀释 | 将最重要信息放在开头和结尾；使用分隔符 |
| **Token 浪费** | 冗余表述消耗大量 Token | 参考 [`token-optimization.md`](prompt-optimizer/token-optimization.md) 进行压缩 |
| **忽略视觉素材** | 有设计稿/截图但只用文字描述 | 参考 [`vision-decompile.md`](prompt-optimizer/vision-decompile.md) 进行反编译 |
| **项目提示词过于抽象** | 需求模糊导致代码质量低 | 参考 [`project-generation.md`](prompt-optimizer/project-generation.md) 使用结构化模板 |
| **假设 AI 有常识** | 省略必要的解释 | 明确说明背景和假设 |
| **过度引导** | 限制了 AI 的创造空间 | 在约束和自由之间找到平衡 |
| **忽略安全** | 未设置安全边界 | 添加安全约束和内容过滤规则 |
| **一次性大任务** | 输出质量下降 | 拆分为子任务，分步骤执行 |

---

## 参考框架与资源

### 提示词框架

| 框架 | 缩写 | 说明 |
|------|------|------|
| **CRISPE** | Capacity + Role + Insight + Statement + Personality + Experiment | 角色驱动的提示词框架 |
| **RTF** | Role + Task + Format | 简洁的三要素框架 |
| **APE** | Action + Purpose + Expectation | 面向行动的框架 |
| **CARE** | Context + Action + Result + Example | 结果导向的框架 |
| **SPARK** | Situation + Problem + Approach + Result + Knowledge | 解决问题的框架 |

### 新增: 视觉反编译框架

| 框架 | 层级 | 说明 |
|------|------|------|
| **VDR** | Visual Describe → Decompile → Render | 从截图到代码的反编译流水线 |
| **4L-VP** | L1 描述 → L2 结构 → L3 规范 → L4 代码 | 四层渐进式反编译方法论 |
| **VDC** | Vision + Design + Code | 视觉驱动的设计到代码工作流 |

### 新增: Token 优化框架

| 框架 | 核心 | 说明 |
|------|------|------|
| **TCM** | Token Budget → Compress → Monitor | Token 预算管理三步骤 |
| **LHP** | Layer(分层) + Hook(注入) + Prune(裁剪) | 模块化的提示词分层与裁剪 |
| **SEA** | Summarize → Extract → Aggregate | 对话历史的摘要、提取与聚合 |

### 本技能模块索引

| 模块 | 文件 | 说明 |
|------|------|------|
| 🎨 文字生图提示词 | [`text-to-image.md`](prompt-optimizer/text-to-image.md) | SD、Midjourney、DALL·E、FLUX 等出图提示词优化 |
| 💻 代码提示词 | [`code-generation.md`](prompt-optimizer/code-generation.md) | 代码生成、调试、重构、审查等 |
| 👁️ 视觉模型反编译 | [`vision-decompile.md`](prompt-optimizer/vision-decompile.md) | 截图/设计稿 → 提示词/代码反编译 |
| 🏗️ 编程项目生成 | [`project-generation.md`](prompt-optimizer/project-generation.md) | 前端页面、全栈应用、组件库完整项目生成 |
| ⚡ Token 优化 | [`token-optimization.md`](prompt-optimizer/token-optimization.md) | 上下文压缩、成本控制、预算管理 |
| 📋 通用框架 | [`general-framework.md`](prompt-optimizer/general-framework.md) | 通用提示词工程方法论与最佳实践 |

### 学习资源

- [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)
- [Google Prompt Design Guide](https://ai.google.dev/gemini-api/docs/prompting-intro)
- [LangChain Prompt Templates](https://python.langchain.com/docs/concepts/prompt_templates/)
- [Prompt Engineering Guide (DAIR.AI)](https://promptingguide.ai)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer) - Token 计数工具
- [Screenshot-to-Code](https://github.com/abi/screenshot-to-code) - 开源截图转代码工具
