# Wispr Flow - Machine + Muse & Calm Notebook

> **核心理念**：Machine + Muse、Voice Rhythm、Calm Notebook，象牙白、奶油黄与淡丁香紫交织的温柔流式交互。

## 适用产品

- AI 语音输入、听写与灵感记录工具、写作助手
- 冥想、创意笔记本、轻柔流式个人效率应用

## 色板与占比 (48 · 22 · 18 · 12)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Canvas (`BG-0`) | Warm Ivory | `#FCFBF5` | 暖象牙白主画布 |
| Mood (`WARM`) | Butter Cream | `#FAF6D9` | 奶油黄柔和情绪区块与次级胶囊按钮 |
| Muse (`SOFT`) | Soft Lilac | `#E7E1FA` | 淡丁香紫灵感区块与高亮状态 |
| Ink (`AAA`) | Obsidian | `#141413` | 黑曜石深黑文字与主操作胶囊按钮 |

## 字体与排版层级 (`Editorial Serif + Figtree`)

- **Display H1**：`60px / 500`，字距 `-0.03em` (Editorial Serif)
- **Section Heading**：`26px / 600`，字距 `-0.02em`
- **Interface Body**：`15px / 400`，行高 `1.55` (`Figtree`)
- **Voice Meta**：`11px / 500`，字距 `+0.06em`

## 形体与间距 (Base 4px，主节奏 32px)

- **按钮风格**：Primary (Obsidian 胶囊) / Lilac (Soft Lilac 胶囊) / Cream (Butter Cream 胶囊)
- **圆角**：Chip `6px`、Input `12px`、Card `18px`、Button `999px`
- **品牌 DNA**：Quiet · Human · Light · Fluid

## 必做与避坑

- **必做**：用大圆角（卡片 `18px`、按钮 `999px`）与淡丁香紫 `#E7E1FA` / 奶油黄 `#FAF6D9` 轻柔色块表达流畅节奏感，并用 `#141413` 黑曜石锚定清晰可读性。
- **避坑**：避免高饱和深紫或锐利硬边表格，保持柔和流动的呼吸感。

## 喂给 AI 的风格指令

```text
参考 Wispr Flow：#FCFBF5 暖象牙白画布，配 #FAF6D9 奶油黄与 #E7E1FA 淡丁香紫柔和色块，正文与主按钮用 #141413 黑曜石，Editorial Serif 衬线大标题 + Figtree 正文，圆角标签 6px / 输入框 12px / 卡片 18px / 按钮 999px 胶囊，轻盈有韵律感。
```

## CSS Design Tokens

```css
:root {
  --bg-ivory: #FCFBF5;
  --bg-cream: #FAF6D9;
  --bg-lilac: #E7E1FA;
  --text-obsidian: #141413;
  --radius-chip: 6px;
  --radius-input: 12px;
  --radius-card: 18px;
  --radius-btn: 999px;
  --space-rhythm: 32px;
  --font-serif: Georgia, "Times New Roman", serif;
  --font-sans: "Figtree", "Inter", -apple-system, sans-serif;
}
```

## 来源参考

- `wisprflow.ai` · Brands with Taste
