# 🎨 文字生图提示词优化

针对 AI 绘图工具（如 Stable Diffusion、Midjourney、DALL·E 3、FLUX、ComfyUI 等）的提示词优化指南。

## 适用场景

- 生成高质量 AI 图像
- 修复图像生成中的常见问题（畸形手、光影错误等）
- 实现特定风格（写实、二次元、像素风、水墨风等）
- 控制构图、色彩、光线等视觉元素

---

## 通用提示词结构框架

一个完整的文生图提示词应包含以下要素：

```
[主体/主题] + [细节描述] + [环境/背景] + [光线/色调] + [风格/媒介] + [构图/视角] + [质量/渲染参数]
```

### 要素详解

| 要素 | 说明 | 示例 |
|------|------|------|
| **主体 (Subject)** | 画面核心对象 | `a beautiful woman`, `a cyberpunk samurai`, `a cute cat` |
| **细节 (Details)** | 主体的特征描述 | `wearing a red kimono`, `with glowing blue eyes`, `golden armor` |
| **环境 (Environment)** | 背景与场景 | `in a neon-lit city street`, `on a misty mountain peak`, `underwater ruins` |
| **光线 (Lighting)** | 光照效果 | `cinematic lighting`, `volumetric fog`, `golden hour`, `studio softbox` |
| **风格 (Style)** | 艺术风格/媒介 | `anime style`, `oil painting`, `photorealistic`, `pixel art`, `sketch` |
| **构图 (Composition)** | 视角与构图 | `close-up portrait`, `wide angle shot`, `bird's eye view`, `symmetrical` |
| **质量 (Quality)** | 画质与渲染 | `8k`, `highly detailed`, `sharp focus`, `masterpiece`, `trending on ArtStation` |

---

## 各工具提示词优化要点

### Stable Diffusion (SDXL / SD1.5)

**正向提示词结构**：
```
(quality tags), (subject), (details), (environment), (style), (composition)
```

- 使用 `()` 提高权重，如 `((masterpiece))`
- 使用 `[ ]` 降低权重
- 使用 `{ }` 精确控制（某些模型）
- Negative prompt 同样重要，排除不需要的元素

**Negative Prompt 常见排除项**：
```
bad anatomy, extra fingers, deformed hands, missing limbs, distorted face,
low quality, blurry, watermark, text, ugly, poorly drawn, mutation
```

### Midjourney

**结构**：`/imagine prompt: [subject] [details] [environment] [style] --ar 16:9 --v 6`

- `--ar` 控制宽高比
- `--v` 指定版本（v6 为最新）
- `--s` 控制风格化程度（0-1000）
- `--iw` 图像权重（图生图时）
- `--no` 排除元素
- `--stylize` 艺术化程度

**Midjourney 特有技巧**：
- 使用 `::` 分割概念进行权重控制，如 `cat::2 dog::1`
- 使用图片 URL 作为参考图
- `--chaos` 控制变化程度

### DALL·E 3

- 偏向自然语言描述，不需要过多 technical tags
- 对长文本理解能力强
- 适合详细场景描述
- 不支持 negative prompt，负面描述要用正面措辞表达

### FLUX

- 对自然语言理解优秀
- 在细节和真实感方面表现出色
- 适合写实风格和复杂场景

---

## 风格专项优化

### 写实摄影风格

```
hyper-realistic photograph of [subject], shot on [camera], [lens],
aperture f/[value], shallow depth of field, natural skin texture,
[lighting], 8k, RAW photo, highly detailed skin pores, subsurface scattering
```

### 二次元/动漫风格

```
anime style illustration of [character], [art style reference],
cel shading, lineart, vibrant colors, [studio] style,
detailed eyes, dynamic pose, clean background
```

### 概念艺术/奇幻

```
fantasy concept art of [subject], by [artist reference],
intricate details, dramatic lighting, epic composition,
unreal engine, volumetric fog, atmospheric perspective
```

### 像素艺术

```
pixel art of [subject], 16-bit style, retro game aesthetic,
limited color palette, crisp pixel edges, grid background,
isometric view, chiptune era style
```

---

## 常见问题与修复技巧

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 畸形手/多余手指 | 模型对手部理解不足 | 添加 `detailed hands, 5 fingers, correct anatomy`；使用负面词 `extra fingers, mutated hands` |
| 面部扭曲 | 面部特征不清晰 | 使用 `(face focus:1.2)`；指定面部特征；使用 ADetailer 插件 |
| 色彩溢出 | 权重过高 | 降低相关词权重；使用 `[ ]` |
| 构图混乱 | 主体描述不清 | 明确主体位置；使用构图词 `centered`, `rule of thirds` |
| 风格混杂 | 风格词冲突 | 集中在一种风格上；移除冲突描述 |

---

## 负面提示词模板

### 通用基础版
```
worst quality, low quality, normal quality, lowres, bad anatomy,
bad hands, extra fingers, blurry, ugly, deformed, distorted,
watermark, text, signature, username, logo, letters
```

### SD 进阶版
```
worst quality, low quality, lowres, bad anatomy, bad hands,
extra fingers, fewer digits, missing fingers, extra digit,
bad proportions, bad limbs, disfigured, ugly, distorted face,
mutated hands, poorly drawn hands, poorly drawn face,
deformed, blurry, out of focus, long neck, long body,
mutated, bad proportions, gross proportions, cloned face,
fat, disgusting, messy, weird colors, monochrome,
watermark, text, signature, username, logo, words, letters
```

---

## 优化工作流

### Phase 1: 需求分析
1. 确定出图目标（写实/二次元/概念艺术等）
2. 确定使用的工具（SD/Midjourney/DALL·E/FLUX）
3. 收集参考图或风格关键词

### Phase 2: 基础提示词构建
1. 使用结构化框架写出基础提示词
2. 添加质量标签
3. 配置参数比例

### Phase 3: 迭代优化
1. 生成初版图像
2. 分析问题（手部、面部、构图等）
3. 针对性修正提示词
4. 重复直到满意

### Phase 4: 高级技巧
- 使用 ControlNet 精确控制姿势/构图
- 使用 LoRA 固定角色/风格
- 使用 Image-to-Image 进行二次精修
- 使用 Inpainting 修复局部问题

---

## 参考资源

- [CivitAI](https://civitai.com) - 模型和提示词参考
- [Lexica](https://lexica.art) - SD 提示词搜索
- [Midjourney Prompt Helper](https://prompt.noonshot.com) - MJ 提示词辅助工具
- [OpenArt](https://openart.ai) - 提示词画廊
- [Stable Diffusion Prompt Book](https://openart.ai/promptbook) - SD 提示词手册
