# Anthropic - Warm Paper & Editorial Serif

> **核心理念**：Warm Paper、Editorial Serif、Bookish Calm，书卷气与人文温度兼备的 AI 品牌美学。

## 适用产品

- AI 助手、研究与出版物官网、深度阅读与写作工具
- 教育、智库、独立博客与高端品牌故事页

## 色板与占比 (48 · 26 · 16 · 10)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Canvas (`BG-1`) | Cream | `#FAF9F5` | 暖米白纸张底色 |
| Ink (`AAA`) | Charcoal | `#141413` | 炭黑主标题、正文与主按钮 |
| Surface (`BG-2`) | Sand | `#E8E6DC` | 次级浅沙色卡片与分割区块 |
| Accent (`3.4:1`) | Terracotta | `#D97757` | 陶土橙品牌点缀与强调按钮 |

## 字体与排版层级 (`Lora + Poppins`)

- **Display H1**：`52px / 500`，字距 `-0.02em` (Lora 衬线体)
- **Section Heading**：`26px / 600`，字距 `-0.02em`
- **Editorial Body**：`16px / 400`，行高 `1.60` (Lora)
- **Meta**：`11px / 500`，字距 `+0.08em`

## 形体与间距 (Base 4px，主节奏 32px)

- **按钮风格**：Primary (Charcoal) / Accent (Terracotta) / Outline
- **圆角**：Tag `6px`、Button `10px`、Card `16px`、Pill `999px`
- **品牌 DNA**：Quiet · Editorial · Light · Soft

## 必做与避坑

- **必做**：用 `#FAF9F5` 暖纸底 + `#E8E6DC` 沙色表面营造温和对比，大标题与长文优先衬线体并留足 `32px` 呼吸间距。
- **避坑**：不要用冷色调蓝紫渐变或生硬纯白；陶土橙 `#D97757` 占比约 10%，保持克制。

## 喂给 AI 的风格指令

```text
参考 Anthropic：#FAF9F5 暖纸底配 #E8E6DC 沙色区块，炭黑 #141413 正文与主按钮，陶土橙 #D97757 作克制品牌点缀，Lora 衬线标题 + Poppins 辅助，圆角标签 6px / 按钮 10px / 卡片 16px，整体安静有书卷气。
```

## CSS Design Tokens

```css
:root {
  --bg-canvas: #FAF9F5;
  --bg-surface: #E8E6DC;
  --text-ink: #141413;
  --accent-terracotta: #D97757;
  --radius-tag: 6px;
  --radius-btn: 10px;
  --radius-card: 16px;
  --radius-pill: 999px;
  --space-rhythm: 32px;
  --font-serif: "Lora", Georgia, serif;
  --font-sans: "Poppins", -apple-system, sans-serif;
}
```

## 来源参考

- `anthropic.com` · Brands with Taste
