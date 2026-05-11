---
name: prompt-optimizer
shortcut: prompt
description: This skill should be used when the user needs to optimize prompts for text-to-image generation, code-related tasks, or general AI interaction. Trigger phrases include "optimize prompt", "improve prompt", "prompt engineering", "write a better prompt", "prompt技巧", "提示词优化".
description_zh: 当用户需要对文字生图、代码生成或通用 AI 交互的提示词进行优化时使用此技能。提供系统化的提示词工程方法和最佳实践。
---

# Prompt Optimizer - 提示词优化技能

系统化提示词优化技能，覆盖多个领域的提示词工程方法。通过结构化框架和最佳实践，帮助用户写出更精准、更高效的提示词。

## 领域模块

本技能包含以下子模块，可根据用户需求导航到对应模块：

| 模块 | 文件 | 适用场景 |
|------|------|----------|
| 🎨 文字生图提示词优化 | [`text-to-image.md`](prompt-optimizer/text-to-image.md) | Stable Diffusion、Midjourney、DALL·E、FLUX 等 AI 绘图工具 |
| 💻 代码相关提示词优化 | [`code-generation.md`](prompt-optimizer/code-generation.md) | 代码生成、调试、重构、解释等编程相关任务 |
| 👁️ 视觉模型反编译提示词 | [`vision-decompile.md`](prompt-optimizer/vision-decompile.md) | 从截图/设计稿反编译出提示词、代码、设计规范 |
| 🏗️ 编程项目提示词生成 | [`project-generation.md`](prompt-optimizer/project-generation.md) | 前端页面、全栈应用、组件库等完整项目代码生成 |
| ⚡ Token 使用优化 | [`token-optimization.md`](prompt-optimizer/token-optimization.md) | 上下文压缩、成本控制、Token 预算管理 |
| 📋 通用提示词优化框架 | [`general-framework.md`](prompt-optimizer/general-framework.md) | 通用的提示词工程方法论，适用于各类 AI 交互场景 |

## 工作流程

### Phase 0: 需求理解

首先明确用户的核心需求：

1. **识别领域**：判断属于哪个子模块
   - 🎨 文字生图 | 💻 代码生成 | 👁️ 视觉反编译 | 🏗️ 项目生成 | ⚡ Token 优化 | 📋 通用
2. **明确目标**：用户想要达到什么效果？
   - 生成更高质量的输出？
   - 修复当前提示词的缺陷？
   - 学习提示词写作方法？
   - 从截图/设计稿反编译出提示词？
   - 生成完整项目代码？
   - 优化 Token 消耗降低成本？
3. **原始提示词**：获取用户当前使用的提示词（如有）
4. **是否包含视觉素材**：如有设计稿/截图，引导到视觉反编译模块
5. **是否需要 Token 审计**：如有成本敏感需求，引导到 Token 优化模块

→ [CHECKPOINT] 确认需求领域和目标，询问用户是否需要进入对应子模块的详细优化流程。

### Phase 1: 诊断分析

对用户当前的提示词进行结构化分析：

1. **完整性检查**：是否包含了关键要素？
2. **模糊性识别**：是否存在模糊、歧义的表述？
3. **结构评估**：提示词的组织结构是否合理？
4. **上下文评估**：是否提供了足够的上下文信息？

→ [CHECKPOINT] 展示诊断结果，指出改进方向。

### Phase 2: 优化建议

根据诊断结果提供针对性优化建议：

1. **结构优化**：重组提示词结构
2. **措辞优化**：替换模糊表述为精确描述
3. **要素补充**：补充缺失的关键要素
4. **示例引导**：提供优质示例作为参考

→ [CHECKPOINT] 展示优化后的提示词，解释每项改进的理由。

### Phase 3: 迭代优化

1. 提供优化后的提示词版本
2. 解释优化思路和原则
3. 询问用户是否需要进一步调整
4. 提供 A/B 测试建议（如适用）

## 核心原则 (八大原则)

| # | 原则 | 说明 | 相关模块 |
|---|------|------|----------|
| 1 | 🎯 **明确性优先** | 清晰具体的指令 > 模糊笼统的描述 | 📋 通用框架 |
| 2 | 👤 **角色设定** | 为 AI 设定明确的角色可以显著提升效果 | 📋 通用框架 |
| 3 | 📐 **结构为王** | 有条理的组织结构大大提升输出质量 | 📋 通用框架 |
| 4 | 🔍 **示例引导** | Few-shot 示例是最有效的优化手段之一 | 📋 通用框架 |
| 5 | 🧠 **分步思考** | 引导 AI 逐步推理能提升复杂任务的准确率 | 📋 通用框架 |
| 6 | 🚧 **约束条件** | 明确的约束条件防止输出偏离预期 | 📋 通用框架 |
| 7 | ⚡ **Token 效率** | 以最小 Token 消耗传递最大信息价值 | [`token-optimization.md`](prompt-optimizer/token-optimization.md) |
| 8 | 👁️ **视觉驱动** | 利用多模态视觉能力实现所见即所得 | [`vision-decompile.md`](prompt-optimizer/vision-decompile.md) |****
