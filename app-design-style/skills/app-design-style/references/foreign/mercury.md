# Mercury - Editorial Bank & Atmospheric Dark

> **核心理念**：Editorial Bank、Atmospheric Dark、Pill Actions，沉稳优雅的新一代数字银行暗色美学。

## 适用产品

- 金融科技、企业银行、资产管理与数据看板
- 高端暗色 SaaS 产品与专业分析平台

## 色板与占比 (50 · 22 · 16 · 12)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Night (`BG-0`) | Deep Night | `#171721` | 深夜蓝黑底色 |
| Primary (`CTA`) | Indigo | `#5266EB` | 核心胶囊 CTA 按钮与高亮 |
| Glow (`SOFT`) | Periwinkle | `#9CB4E8` | 柔和冷蓝光晕、次级强调与衬线高亮 |
| Ink (`AAA`) | Mist | `#EDEDF3` | 雾白正文与高可读数据文字 |

## 字体与排版层级 (`Arcadia + Tiempos`)

- **Display H1**：`58px / 420`，字距 `-0.04em`
- **Broadsheet Serif**：`28px / 400` (`Tiempos`)
- **Banking Body**：`15px / 400`，行高 `1.55` (`Arcadia`)
- **Tabular Money**：`12px / 400` (`font-variant-numeric: tabular-nums`)

## 形体与间距 (Base 4px，主节奏 32px)

- **按钮风格**：Primary (Indigo 胶囊) / Frosted (磨砂暗胶囊) / Mist (雾白胶囊)
- **圆角**：Tag `6px`、Input `10px`、Card `14px`、Button `999px`
- **品牌 DNA**：Quiet · Editorial · Dark · Calm

## 必做与避坑

- **必做**：金额与财务数据统一开启 `tabular-nums` 等宽对齐；主次按钮统一采用 `999px` 胶囊形态配柔和磨砂质感。
- **避坑**：标题保持轻盈优雅字重（`400-420`），避免粗笨的 `800` 黑体破坏高端银行气质。

## 喂给 AI 的风格指令

```text
参考 Mercury：#171721 深夜蓝黑底，雾白 #EDEDF3 正文，主操作用 #5266EB Indigo 胶囊按钮（999px），#9CB4E8 柔和浅蓝点缀，无衬线 + Tiempos 优雅衬线混排（轻量 400-420 字重），金额用 tabular-nums 等宽数字，输入框 10px / 卡片 14px 圆角。
```

## CSS Design Tokens

```css
:root {
  --bg-night: #171721;
  --brand-indigo: #5266EB;
  --accent-glow: #9CB4E8;
  --text-mist: #EDEDF3;
  --radius-tag: 6px;
  --radius-input: 10px;
  --radius-card: 14px;
  --radius-btn: 999px;
  --space-rhythm: 32px;
  --font-sans: "Arcadia", "Inter", -apple-system, sans-serif;
  --font-serif: "Tiempos Text", Georgia, serif;
}
```

## 来源参考

- `mercury.com` · Brands with Taste
