# 👁️ 视觉模型反编译提示词

针对具备视觉理解能力的多模态模型（如 GPT-4V/4o、Claude 3.5 Sonnet/Vision、Gemini Pro Vision、Qwen-VL 等），从图像/截图中反编译出高质量提示词的专业指南。

## 适用场景

- **UI 设计稿反编译**：从设计稿截图反编译出完整的前端页面提示词
- **图片描述转提示词**：将参考图片转换成文生图工具的提示词
- **截图还原**：从应用/网页截图反编译出实现代码的提示词
- **品牌视觉分析**：从品牌素材中提取视觉规范（色彩、字体、风格）
- **竞品分析**：从竞品截图中提取设计思路并生成优化方案
- **图表/数据可视化反编译**：从图表截图反编译出数据与渲染代码

---

## 核心框架

### 视觉反编译提示词通用结构

```
[角色设定：视觉分析师/设计师] + 
[图像描述：对图像内容的客观描述] + 
[目标任务：要反编译出的内容类型] + 
[输出格式：结构化或自然语言] + 
[约束条件：精度、细节层级等]
```

### 反编译的四大层级

| 层级 | 内容 | 适用场景 |
|------|------|----------|
| **L1: 描述层** | 图像内容的文字描述 | 快速理解图像内容 |
| **L2: 结构层** | 布局、组件、层级关系 | UI 分析、网页截图 |
| **L3: 规范层** | 颜色、字体、间距、风格规则 | 设计系统提取 |
| **L4: 代码层** | 可执行的代码实现 | 前端页面生成 |

---

## 模块一：UI 设计稿 → 前端页面提示词反编译

### 基本反编译模板

```
You are a senior front-end developer and UI analyst with expertise in 
reverse-engineering design to code.

I'm providing you with a screenshot of a [UI type: webpage/mobile app/dashboard]. 
Please analyze the image and provide:

## Level 1: Visual Description
Describe what you see in the screenshot, including:
- Layout structure (header, content areas, sidebar, footer, etc.)
- Color scheme (primary, secondary, accent colors)
- Typography (font styles, sizes, hierarchy)
- Spacing and alignment patterns
- Interactive elements (buttons, forms, navigation)

## Level 2: Component Breakdown
Break down the UI into reusable components:
[List each component with its purpose and visual characteristics]

## Level 3: Design Specification
Extract the design system:
- Primary color palette (hex codes)
- Font stack and sizes
- Border radius, shadows, spacing units
- Icon style and size

## Level 4: Implementation Code
Generate the code to implement this UI.
[Specify framework: React/Vue/HTML+CSS/Tailwind]
```

### 精确 HTML/CSS 反编译模板

```
Analyze this UI screenshot and generate production-ready code.

Task: Convert this design to [HTML + Tailwind CSS / React + Styled Components / Vue].

Requirements:
- Pixel-perfect reproduction (or as close as possible)
- Responsive design considerations
- Accessible markup (ARIA labels, semantic HTML)
- Use [CSS Grid / Flexbox] for layout
- All colors should be extracted as CSS custom properties

Output format:
1. Extracted design tokens (colors, typography, spacing)
2. Component tree
3. Complete code
4. Notes on any assumptions made

[Attach image]
```

### 移动端 App 界面反编译模板

```
You are a mobile UI/UX analyst. Analyze this mobile app screenshot and:

1. Identify the platform (iOS / Android / Cross-platform)
2. List all UI components and their layout constraints
3. Extract the color palette and typography
4. Describe the navigation pattern
5. Suggest the equivalent [SwiftUI / Jetpack Compose / React Native] implementation
6. Provide the core component code

Focus on:
- Safe area handling
- Platform-specific design patterns (iOS HIG vs Material Design)
- Touch interaction areas (minimum 44pt tappable targets)
```

---

## 模块二：参考图片 → 文生图提示词反编译

### 图片转文生图提示词模板

```
You are an expert prompt engineer for AI image generation. 
Analyze this reference image and reverse-engineer it into a 
complete text-to-image prompt that could reproduce a similar image.

Provide:

## Style Analysis
- Art style (photorealistic, anime, oil painting, 3D render, etc.)
- Influences and artist references
- Medium (digital art, film photography, traditional painting)

## Technical Breakdown
- Camera specs (if photographic): lens, aperture, focal length
- Lighting: key light, fill light, back light, ambient light
- Color grading: color temperature, tint, saturation, contrast
- Composition: framing, rule of thirds, depth of field

## Optimized Prompt
[Generate the final prompt optimized for the target tool]

Target tool: [Stable Diffusion / Midjourney / DALL·E / FLUX]
Style weight: [photorealistic / stylized / balanced]
```

### 风格迁移反编译模板

```
Analyze the visual style of this reference image and create 
a "style prompt" that can be applied to other subjects.

## Style Fingerprint
- Color palette (extract 5-8 dominant colors as hex codes)
- Texture characteristics
- Brush stroke / rendering technique
- Lighting signature
- Compositional patterns

## Style Transfer Prompt
A prompt template that preserves the style but allows subject replacement:

```
[style: [extracted style description]]
[subject: [placeholder]]
[with [extracted characteristics]]
```

## Adaptation Notes
- Which elements are style-defining vs content-specific?
- What prompt parameters would best reproduce this style?
```

---

## 模块三：数据可视化反编译

### 图表 → 代码 + 数据反编译

```
You are a data visualization expert. Analyze this chart/graph screenshot:

1. Identify the chart type (bar, line, pie, scatter, heatmap, etc.)
2. Reverse-engineer the underlying data structure
3. Extract the visual encoding:
   - X/Y axis mappings and scales
   - Color encoding
   - Size/shape encoding
   - Annotations and labels
4. Identify the visualization library style (ECharts, D3.js, Chart.js, etc.)
5. Generate equivalent code using [target library]

Extra focus on:
- Data accuracy (estimate values if exact extraction isn't possible)
- Animation/transition effects
- Interactive features (tooltips, zoom, filters)
- Accessibility considerations (color blindness, screen readers)
```

### Dashboard 仪表盘反编译模板

```
Analyze this dashboard screenshot comprehensively:

## Layout
- Grid structure (columns, rows, responsive breakpoints)
- Widget/card sizes and proportions
- Information hierarchy

## Data Sources
- For each widget, identify:
  - Metric type (KPI, trend, distribution, comparison)
  - Data granularity (real-time, daily, monthly)
  - Visualization type

## Interactivity
- Filters and controls
- Drill-down capabilities
- Time range selectors

## Implementation
Generate a complete dashboard implementation using [React/Vue + library].
```

---

## 模块四：品牌视觉反编译

## 品牌规范提取模板

```
You are a brand identity analyst. Analyze the provided brand materials 
and extract a complete brand visual specification:

## Color System
- Primary palette (with hex codes)
- Secondary/accent colors
- Neutral/background colors
- Color usage rules

## Typography
- Heading fonts and sizes
- Body text fonts and sizes
- Line height and letter spacing

## Visual Elements
- Logo usage and clear space
- Iconography style
- Photography/graphic style
- Illustration style

## Application Rules
- Common layout patterns
- Spacing system
- Component style (buttons, cards, inputs)

Output as a structured brand guidelines document in markdown format.
```

---

## 模块五：竞品 UI 分析反编译

```
You are a UX competitive analyst. Analyze this screenshot from a competitor's product:

## Feature Extraction
- List all visible features and functionality
- Identify unique design patterns
- Note information architecture

## UX Analysis
- Task flow: what can a user accomplish?
- Friction points: what might be confusing?
- Delight moments: what works well?

## Improvement Opportunities
- What's missing or could be enhanced?
- How would you redesign this for better UX?

## Implementation Guide
- Provide a prompt to recreate this with improvements
- Key differentiators to highlight
```

---

## 反编译提示词优化技巧

### 1. 多角度描述策略

同一张截图，从不同专业角度描述可以获得不同深度的反编译结果：

| 角度 | 提示词关键词 | 输出侧重 |
|------|-------------|----------|
| 🎨 设计师角度 | `color palette`, `typography`, `spacing`, `visual hierarchy` | 设计规范 |
| 🔧 前端角度 | `component tree`, `state management`, `API integration` | 代码实现 |
| 📱 UX 角度 | `user flow`, `interaction pattern`, `accessibility` | 用户体验 |
| 📊 产品角度 | `features`, `information architecture`, `conversion` | 产品策略 |

### 2. 渐进式反编译（Multi-pass）

不期望一次完成所有反编译，而是逐步深入：

```
Pass 1: "Give me a high-level overview of what this screenshot contains"
Pass 2: "Now identify the color palette and typography in detail"  
Pass 3: "Based on the structure you identified, generate the layout code"
Pass 4: "Add the visual styling to match the original design"
```

### 3. 反编译精度控制

```
Precision level: [1-5]
1 = Rough approximation (quick conceptual understanding)
2 = Structural accuracy (layout, component positions correct)
3 = Visual accuracy (colors, fonts, spacing close to original)
4 = Pixel-accurate (exact color values, precise measurements)
5 = Production-ready (fully responsive, accessible, optimized code)
```

### 4. 反编译 + 增强模式

先反编译现有设计，再增加改进指令：

```
First, analyze this design and provide the specs.
Then, modify it to:
- Add dark mode support
- Improve accessibility (WCAG AA compliance)
- Optimize for mobile-first responsive design
- Add micro-interactions and animations
```

---

## 各视觉模型能力对比

| 模型 | 视觉能力 | 反编译优势 | 局限 |
|------|----------|------------|------|
| **GPT-4o** | ⭐⭐⭐⭐⭐ | 多模态深度融合，代码生成强 | 对微小细节可能遗漏 |
| **Claude 3.5 Sonnet** | ⭐⭐⭐⭐⭐ | UI 分析精确，输出结构化好 | 对复杂图表数据提取偏保守 |
| **Gemini Pro Vision** | ⭐⭐⭐⭐ | 多语言支持好，适合多语种 UI | 代码质量不如 GPT-4o |
| **Qwen-VL-Max** | ⭐⭐⭐⭐ | 中文 UI 理解优秀 | 英文场景略逊 |
| **Claude 3 Opus** | ⭐⭐⭐⭐ | 深度设计分析，细节丰富 | 速度较慢 |

---

## 常见反编译失败场景

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| **色彩偏差** | 模型对 hex 色值判断不准 | 要求模型输出 "近似色值 + 手动微调建议" |
| **布局比例失真** | 模型对像素级精度有限 | 使用描述性布局词 (`grid-template-columns: 1fr 2fr`) |
| **文字内容虚构** | 模型不认识截图中的具体文字 | 标注 "文字内容仅供参考，需替换为实际文案" |
| **忽略动态交互** | 静态截图无法反映交互 | 提供多张截图（不同状态）、说明交互逻辑 |
| **风格混淆** | 多风格混杂时难以区分 | 分图层/分区域逐一反编译 |

---

## 参考资源

- [GPT-4 Vision Guide](https://platform.openai.com/docs/guides/vision) - OpenAI 视觉指南
- [Claude Vision](https://docs.anthropic.com/en/docs/build-with-claude/vision) - Anthropic 视觉能力文档
- [Gemini Vision](https://ai.google.dev/gemini-api/docs/vision) - Google 视觉 API
- [Screenshot-to-Code](https://github.com/abi/screenshot-to-code) - 开源截图转代码工具
- [Design-to-Code 最佳实践](https://designcode.io) - 设计转代码方法论
