# Granola - Gorpcore UI & Calm Notepad

> **核心理念**：Gorpcore UI、Calm Notepad、Warm Human，自然橄榄绿与燕麦纸底的治愈系笔记美学。

## 适用产品

- AI 会议纪要、个人笔记、日记与反思工具
- 生活方式、健康记录、温和人性化的效率应用

## 色板与占比 (52 · 22 · 16 · 10)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Paper (`BG-1`) | Oat | `#F7F7F2` | 温暖燕麦米白纸张底色 |
| Ink (`AAA`) | Charcoal | `#292929` | 柔和深炭灰正文与深色按钮 |
| Primary (`OLIVE`) | Granola | `#B2C248` | 自然橄榄绿主按钮、品牌视觉与活跃标记 |
| Pop (`TAG`) | Sun | `#FEBE29` | 阳光黄高亮标签、重点摘录与情绪点缀 |

## 字体与排版层级 (`Quadrant + Melange`)

- **Display H1**：`68px / 500`，字距 `-0.02em`
- **Section Heading**：`28px / 500`，字距 `-0.02em`
- **Notes Body**：`16px / 400`，行高 `1.55`
- **Meta**：`11px / 500`，字距 `+0.06em`

## 形体与间距 (Base 4px，主节奏 32px)

- **按钮风格**：Primary (Granola 橄榄绿胶囊) / Dark (Charcoal 胶囊) / Paper (燕麦纸胶囊)
- **圆角**：Image `4px`、Input `10px`、Card `16px`、Button `999px`
- **品牌 DNA**：Quiet · Human · Light · Soft

## 必做与避坑

- **必做**：保持温暖自然的低饱和有机色感（燕麦白 `#F7F7F2` + 橄榄绿 `#B2C248`），橄榄绿按钮上配深炭灰 `#292929` 文字以确保对比度。
- **避坑**：避免冰冷的科技蓝、纯黑纯白高反差或尖锐冰冷的表格边框。

## 喂给 AI 的风格指令

```text
参考 Granola：#F7F7F2 燕麦纸底配 #292929 柔和深炭灰正文，主操作用 #B2C248 橄榄绿胶囊按钮（配深色字），标签与高亮用 #FEBE29 阳光黄，人文衬线/混合字体（中轻 500 字重），图片 4px / 输入框 10px / 卡片 16px / 按钮 999px，温和有呼吸感。
```

## CSS Design Tokens

```css
:root {
  --bg-oat: #F7F7F2;
  --text-charcoal: #292929;
  --brand-olive: #B2C248;
  --accent-sun: #FEBE29;
  --radius-image: 4px;
  --radius-input: 10px;
  --radius-card: 16px;
  --radius-btn: 999px;
  --space-rhythm: 32px;
  --font-display: "Quadrant", Georgia, serif;
  --font-sans: "Melange", "Inter", -apple-system, sans-serif;
}
```

## 来源参考

- `granola.ai` · Brands with Taste
