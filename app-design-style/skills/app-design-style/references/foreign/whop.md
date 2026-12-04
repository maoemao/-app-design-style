# Whop - Vermilion Accent & High Contrast

> **核心理念**：Vermilion Accent、High Contrast、Zero Gradients，拒绝渐变、街头感强的高对比数字商品交易美学。

## 适用产品

- 数字商品交易市场、创作者变现平台、社群会员商城
- 年轻化高转化落地页、潮流消费与活动页

## 色板与占比 (45 · 30 · 15 · 10)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Primary (`4.1:1`) | Vermilion | `#FA4616` | 朱砂红主 CTA 按钮、核心品牌区、强转化视觉锚点 |
| Ink (`AAA`) | Charcoal | `#141414` | 深炭黑标题、正文与次级实心按钮 |
| Surface (`BG-2`) | Stone | `#EAE8E3` | 暖石灰色表面与次级区块 |
| Tint (`SOFT`) | Blush | `#FFF0EC` | 极浅绯红底色，用于柔和提示与高亮标签 |

## 字体与排版层级 (`Acid Grotesk + Inter`)

- **Display H1**：`56px / 800`，字距 `-0.05em`
- **Section Heading**：`28px / 700`，字距 `-0.03em`
- **Interface Body**：`15px / 500`，行高 `1.45`
- **Meta**：`11px / 500`，字距 `+0.08em`

## 形体与间距 (Base 4px，主节奏 32px)

- **按钮风格**：Primary (Vermilion) / Secondary (Charcoal) / Outline
- **圆角**：Badge `4px`、Button `9px`、Card `14px`、Pill `999px`
- **品牌 DNA**：Loud · Street · Light · Sharp

## 必做与避坑

- **必做**：坚持“Zero Gradients”纯色高对比，用极粗紧字距标题（`800` 字重、`-0.05em`）搭配 `#FA4616` 朱砂红制造冲击力。
- **避坑**：绝对不要加渐变或柔和发光阴影；弱提示区用 `#FFF0EC` 浅绯红而非满屏大红。

## 喂给 AI 的风格指令

```text
参考 Whop：零渐变高对比风格，浅底配 #EAE8E3 石灰区块，#141414 炭黑超粗紧字距标题（800 字重、-0.05em），主操作用 #FA4616 朱砂红，柔和衬底用 #FFF0EC，Acid Grotesk + Inter 字体，徽章 4px / 按钮 9px / 卡片 14px 圆角。
```

## CSS Design Tokens

```css
:root {
  --brand-vermilion: #FA4616;
  --text-charcoal: #141414;
  --bg-surface: #EAE8E3;
  --bg-tint: #FFF0EC;
  --radius-badge: 4px;
  --radius-btn: 9px;
  --radius-card: 14px;
  --radius-pill: 999px;
  --space-rhythm: 32px;
  --font-display: "Acid Grotesk", "Inter", -apple-system, sans-serif;
  --font-sans: "Inter", -apple-system, sans-serif;
}
```

## 来源参考

- `whop.com` · Brands with Taste
