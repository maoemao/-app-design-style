# Stripe - API Craft & Crisp Elevation

> **核心理念**：Diagonal Mesh、API Craft、Crisp Elevation，兼具专业金融可信度与开发者精致感。

## 适用产品

- 支付与金融基础设施、API 平台、开发者文档与控制台
- 高端 B2B SaaS 官网与产品展示页

## 色板与占比 (46 · 26 · 18 · 10)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Primary (`4.8:1`) | Blurple | `#635BFF` | 主 CTA 按钮、核心品牌标识 |
| Slate (`AAA`) | Deep Navy | `#0A2540` | 深海蓝主标题、深色区块、次级深色按钮 |
| Mesh (`ACCENT`) | Cyan | `#00D4FF` | 对角网格渐变点缀、高亮指示 |
| Canvas (`BG-1`) | Ice Gray | `#F6F9FC` | 浅冰灰页面底色，衬托白卡与柔和阴影 |

## 字体与排版层级 (`Söhne + JetBrains Mono`)

- **Display H1**：`64px / 700`，字距 `-0.04em`
- **Section Heading**：`28px / 600`，字距 `-0.03em`
- **API Body**：`15px / 400`，行高 `1.55`
- **Code**：`12px / 500` (`JetBrains Mono`)

## 形体与间距 (Base 4px，主节奏 32px)

- **按钮风格**：Primary (Blurple 胶囊) / Slate (Deep Navy) / Outline
- **圆角**：Code `4px`、Input `8px`、Card `12px`、Button `999px`
- **品牌 DNA**：Expressive · Institutional · Light · Precise

## 必做与避坑

- **必做**：用 `#F6F9FC` 冰灰底配高质感柔和层次阴影白卡；正文字体用深海军蓝 `#0A2540` 而非纯黑。
- **避坑**：Cyan `#00D4FF` 仅作网格渐变或微弱高亮，绝不直接做浅底正文色。

## 喂给 AI 的风格指令

```text
参考 Stripe：#F6F9FC 冰灰底配干净层次白卡，深海蓝 #0A2540 正文与标题，主按钮用 #635BFF Blurple 胶囊（999px），#00D4FF Cyan 仅作斜向 Mesh 渐变点缀，Söhne + JetBrains Mono 字体，Code 4px / 输入框 8px / 卡片 12px 圆角。
```

## CSS Design Tokens

```css
:root {
  --bg-canvas: #F6F9FC;
  --text-slate: #0A2540;
  --brand-blurple: #635BFF;
  --accent-cyan: #00D4FF;
  --radius-code: 4px;
  --radius-input: 8px;
  --radius-card: 12px;
  --radius-btn: 999px;
  --space-rhythm: 32px;
  --font-sans: "Sohne", "Inter", -apple-system, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;
}
```

## 来源参考

- `stripe.com` · Brands with Taste
