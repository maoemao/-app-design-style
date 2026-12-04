# Ramp - Clinical Finance & 8% Yellow Rule

> **核心理念**：Weight 400、8% Yellow Rule、Two-Tone Type，冷静克制的财务级界面，用 8% 荧光黄精准收拢行动点。

## 适用产品

- 企业费控、财务账本、报销与预算管理系统
- 严谨高效的数据表格、机构级 B2B 金融 SaaS

## 色板与占比 (48 · 24 · 20 · 8)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Canvas (`BG-0`) | Paper | `#FDFDFC` | 极浅纸白画布 |
| Frame (`BG-1`) | Stone | `#F3F1EE` | 浅石色框架、次级面板与按钮 |
| Ink (`AAA`) | Carbon | `#1A1919` | 炭黑主文字、深色按钮、黄底按钮上的文字 |
| Action (`8% CTA`) | Ramp Yellow | `#E4F222` | 严格控制在 8% 以内的核心荧光黄 CTA |

## 字体与排版层级 (`TWK Lausanne + Mono`)

- **Display H1**：`56px / 400`，字距 `-0.04em`
- **Two-tone Heading**：`28px / 400`，`60% Ink` 双色调标题
- **Ledger Body**：`15px / 400`，行高 `1.50`
- **Tabular (`Tnum`)**：`12px / 500`

## 形体与间距 (Base 4px，主节奏 24px)

- **按钮风格**：Primary (Ramp Yellow + Carbon 字) / Carbon / Stone
- **圆角**：Tag `4px`、Button `8px`、Card `12px`、Pill `999px`
- **品牌 DNA**：Quiet · Institutional · Light · Clinical

## 必做与避坑

- **必做**：坚持全站轻量 `400` 字重 + 双色调标题（主词 100% 炭黑、副词 60% 灰）；荧光黄 `#E4F222` 必须配 `#1A1919` 深字。
- **避坑**：严格遵守“8% Yellow Rule”，荧光黄绝不铺底或用于装饰边框；黄底绝不配白字。

## 喂给 AI 的风格指令

```text
参考 Ramp：#FDFDFC 纸白底配 #F3F1EE 石灰框架，炭黑 #1A1919 正文，荧光黄 #E4F222 严格控制在 8% 以内只做主按钮（配 #1A1919 深字），全站轻量 400 字重配双色调标题，数字开启 tabular-nums，标签 4px / 按钮 8px / 卡片 12px 圆角。
```

## CSS Design Tokens

```css
:root {
  --bg-paper: #FDFDFC;
  --bg-frame: #F3F1EE;
  --text-carbon: #1A1919;
  --text-muted: rgba(26, 25, 25, 0.6);
  --action-yellow: #E4F222;
  --radius-tag: 4px;
  --radius-btn: 8px;
  --radius-card: 12px;
  --radius-pill: 999px;
  --space-rhythm: 24px;
  --font-sans: "TWK Lausanne", "Inter", -apple-system, sans-serif;
  --font-mono: ui-monospace, SFMono-Regular, monospace;
}
```

## 来源参考

- `ramp.com` · Brands with Taste
