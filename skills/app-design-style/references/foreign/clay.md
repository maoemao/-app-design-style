# Clay - Craft + Data & Tactile Color Blocks

> **核心理念**：Craft + Data、Tactile 3D、Color Blocks，用温暖奶油底、深青色锚点与活泼色块让数据工具充满趣味。

## 适用产品

- 数据富化、增长营销与 GTM 自动化工作流平台
- 创意型 SaaS、可视化数据编排与协作工具

## 色板与占比 (46 · 20 · 18 · 16)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Canvas (`WARM`) | Warm Cream | `#FFFAF0` | 暖奶油白主画布 |
| Anchor (`AAA`) | Deep Teal | `#1A3A3A` | 深青墨色标题、品牌锚点与稳重深色区块 |
| Pop (`CARD`) | Hot Pink | `#FF4D8B` | 亮玫粉活泼按钮、焦点卡片与数据高亮 |
| Warm (`POP`) | Ochre | `#E8B94A` | 赭石黄温暖色块、次级强调与图标底色 |

## 字体与排版层级 (`Rounded Grotesk + Inter`)

- **Display H1**：`64px / 500`，字距 `-0.04em` (Rounded Grotesk)
- **Section Heading**：`28px / 600`，字距 `-0.02em`
- **Data UI**：`15px / 400`，行高 `1.50` (`Inter`)
- **Enrich Meta**：`11px / 500`，字距 `+0.06em`

## 形体与间距 (Base 4px，主节奏 32px)

- **按钮风格**：Primary (Deep Teal / Ink) / Playful (Hot Pink) / Soft (Warm Cream)
- **圆角**：Badge `8px`、Button `12px`、Card `18px`、Block `24px`
- **品牌 DNA**：Playful · Warm · Light · Rounded

## 必做与避坑

- **必做**：用 `#1A3A3A` 深青色稳住页面骨架，再以圆润大色块（`18-24px` 圆角）搭配 `#FF4D8B` 玫粉和 `#E8B94A` 赭黄增加触感与亲和力。
- **避坑**：避免冰冷的纯灰企业表格风；亮色块之间留足 `#FFFAF0` 暖奶油留白避免杂乱。

## 喂给 AI 的风格指令

```text
参考 Clay：#FFFAF0 暖奶油底，用 #1A3A3A 深青色作文字与视觉锚点，搭配 #FF4D8B 亮玫粉与 #E8B94A 赭石黄活泼色块，圆润无衬线大标题 + Inter 数据正文，圆角徽章 8px / 按钮 12px / 卡片 18px / 大区块 24px，既有数据清晰度又有手作趣味感。
```

## CSS Design Tokens

```css
:root {
  --bg-cream: #FFFAF0;
  --text-teal: #1A3A3A;
  --accent-pink: #FF4D8B;
  --accent-ochre: #E8B94A;
  --radius-badge: 8px;
  --radius-btn: 12px;
  --radius-card: 18px;
  --radius-block: 24px;
  --space-rhythm: 32px;
  --font-display: "Plus Jakarta Sans", "Inter", -apple-system, sans-serif;
  --font-sans: "Inter", -apple-system, sans-serif;
}
```

## 来源参考

- `clay.com` · Brands with Taste
