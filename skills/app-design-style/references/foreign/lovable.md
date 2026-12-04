# Lovable - Warm Paper & Creator Energy

> **核心理念**：Warm Paper、Heart Spectrum、Creator Energy，温暖纸白底色与充满创造力的霓虹渐变能量点缀。

## 适用产品

- AI 应用构建器、无代码/低代码创作平台、设计工具
- 创作者产品官网、互动式 Prompt 工作台

## 色板与占比 (52 · 22 · 14 · 12)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Paper (`BG-0`) | Warm White | `#FCFBF8` | 温暖米白画布，降低高频操作视觉疲劳 |
| Carbon (`AAA`) | Carbon | `#1C1C1C` | 主标题、正文与纯黑主操作胶囊按钮 |
| Heart (`GRAD`) | Magenta | `#FF0178` | 品牌心形渐变起点、高亮标签与创造力点缀 |
| Spark (`GRAD`) | Electric Blue | `#4B73FF` | 渐变终点、AI 灵感火花与激活态 |

## 字体与排版层级 (`Camera Plain + Inter`)

- **Display H1**：`58px / 700`，字距 `-0.04em`
- **Section Heading**：`26px / 600`，字距 `-0.03em`
- **Builder UI**：`15px / 400`，行高 `1.50`
- **Prompt Meta**：`11px / 500`，字距 `+0.06em`

## 形体与间距 (Base 4px，主节奏 32px)

- **按钮风格**：Primary (Carbon 胶囊) / Gradient (洋红-电蓝渐变胶囊) / Soft (浅暖灰胶囊)
- **圆角**：Chip `8px`、Input `14px`、Card `20px`、Button `999px`
- **品牌 DNA**：Energetic · Warm · Light · Rounded

## 必做与避坑

- **必做**：用大面积 `#FCFBF8` 暖纸白 + `#1C1C1C` 炭黑撑起清晰骨架，卡片采用亲和的 `20px` 大圆角，渐变只用在关键“生成/构建”按钮或品牌徽标。
- **避坑**：不要把洋红 `#FF0178` 和电蓝 `#4B73FF` 铺满整个背景导致刺眼失焦。

## 喂给 AI 的风格指令

```text
参考 Lovable：#FCFBF8 暖白纸底配 #1C1C1C 炭黑正文与主按钮，仅在核心生成按钮和品牌点缀使用 #FF0178 洋红到 #4B73FF 电蓝渐变，Camera Plain + Inter 字体，圆角标签 8px / 输入框 14px / 卡片 20px / 按钮 999px 胶囊，温暖而有创造力。
```

## CSS Design Tokens

```css
:root {
  --bg-paper: #FCFBF8;
  --text-carbon: #1C1C1C;
  --grad-heart: #FF0178;
  --grad-spark: #4B73FF;
  --radius-chip: 8px;
  --radius-input: 14px;
  --radius-card: 20px;
  --radius-btn: 999px;
  --space-rhythm: 32px;
  --font-sans: "Camera Plain", "Inter", -apple-system, sans-serif;
}
```

## 来源参考

- `lovable.dev` · Brands with Taste
