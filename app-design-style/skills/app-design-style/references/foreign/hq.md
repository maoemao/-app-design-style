# HQ - Infra Minimal & CLI Native

> **核心理念**：Infra Minimal、Spectrum Mark、CLI Native，极简暗黑基础设施美学配高辨识度光谱主操作。

## 适用产品

- 云基础设施、CLI 工具、开发者平台、AI Agent 部署平台
- 技术产品官网、终端命令引导页与监控仪表盘

## 色板与占比 (54 · 22 · 14 · 10)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Canvas (`BG-0`) | Obsidian | `#0B0B0E` | 极深黑曜石暗色画布 |
| Start (`GRAD`) | Indigo | `#4F46E5` | 品牌光谱渐变起点 |
| Mid (`GRAD`) | Violet | `#A855F7` | 品牌光谱渐变中段 |
| End (`GRAD`) | Rose | `#F472B6` | 品牌光谱渐变终点 |

## 字体与排版层级 (`Inter + JetBrains Mono`)

- **Display H1**：`54px / 700`，字距 `-0.04em`
- **Section Heading**：`26px / 600`，字距 `-0.03em`
- **System Body**：`15px / 400`，行高 `1.50` (`Inter`)
- **CLI**：`12px / 500` (`JetBrains Mono`)

## 形体与间距 (Base 4px，主节奏 24px)

- **按钮风格**：Primary (Indigo-Violet-Rose 光谱渐变) / Dark (暗色细边) / CLI (终端复制条)
- **圆角**：Code `4px`、Button `8px`、Card `12px`、Badge `999px`
- **品牌 DNA**：Quiet · Technical · Dark · Sharp

## 必做与避坑

- **必做**：大面积保持 `#0B0B0E` 极简暗底与锐利微边框，把 Indigo `#4F46E5` -> Violet `#A855F7` -> Rose `#F472B6` 三色光谱集中在 Hero 徽标、主 CTA 按钮和核心高亮上；突出 `npx` CLI 快捷复制块。
- **避坑**：不要把彩虹渐变滥用到每个卡片边框和副标题上，确保技术控制台本身的冷静可读。

## 喂给 AI 的风格指令

```text
参考 HQ：#0B0B0E 黑曜石极简暗底配微边框面板，仅在主 CTA 按钮与品牌标识使用 #4F46E5 -> #A855F7 -> #F472B6 三色光谱渐变，Inter + JetBrains Mono 字体，突出 CLI 命令条，Code 4px / 按钮 8px / 卡片 12px 圆角，锐利克制的基础设施风。
```

## CSS Design Tokens

```css
:root {
  --bg-obsidian: #0B0B0E;
  --grad-start: #4F46E5;
  --grad-mid: #A855F7;
  --grad-end: #F472B6;
  --grad-brand: linear-gradient(135deg, #4F46E5 0%, #A855F7 50%, #F472B6 100%);
  --radius-code: 4px;
  --radius-btn: 8px;
  --radius-card: 12px;
  --radius-badge: 999px;
  --space-rhythm: 24px;
  --font-sans: "Inter", -apple-system, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;
}
```

## 来源参考

- `hqforwork.com` · Brands with Taste
