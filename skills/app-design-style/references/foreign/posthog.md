# PostHog - Anti-Corporate & OS Nostalgia

> **核心理念**：Anti-Corporate、OS Nostalgia、Hand-Drawn Wit，反大厂刻板印象、复古桌面窗口感与俏皮触感。

## 适用产品

- 开发者分析工具、开源项目官网、技术文档站
- 独立开发者产品、极客社区与趣味工具应用

## 色板与占比 (50 · 22 · 16 · 12)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Canvas (`LINEN`) | Sage Linen | `#EEEFE9` | 复古亚麻米灰底色 |
| CTA (`AMBER`) | Hog Gold | `#F7A501` | 琥珀金主行动按钮（配深黑字与实线底边） |
| Link (`POP`) | Hog Orange | `#F54E00` | 亮橙色链接、高亮标注与活跃状态 |
| Accent (`AA`) | Cobalt | `#1D4AFF` | 钴蓝色辅助强调与数据图表色 |

## 字体与排版层级 (`IBM Plex Sans + Mono`)

- **Display H1**：`54px / 700`，字距 `-0.03em`
- **Section Heading**：`26px / 700`，字距 `-0.02em`
- **Docs Body**：`15px / 400`，行高 `1.55`
- **CLI / Code**：`12px / 500`

## 形体与间距 (Base 4px，主节奏 24px)

- **按钮风格**：Primary (Hog Gold + 厚实底边按压感) / Dark / Outline
- **圆角**：Tag `4px`、Button `6px`、Window `8px`、Pill `999px`
- **品牌 DNA**：Loud · Indie · Light · Tactile

## 必做与避坑

- **必做**：用 `#EEEFE9` 温暖亚麻底配合清晰的实线描边与 3D 按压触感按钮（底部 `2-3px` 实线阴影），营造复古操作系统窗口趣味。
- **避坑**：不要做成圆润光滑的苹果风或冷淡企业 SaaS；保持硬朗干脆的小圆角（`4-8px`）与 `IBM Plex` 工程师气质。

## 喂给 AI 的风格指令

```text
参考 PostHog：#EEEFE9 亚麻米灰底，主按钮用 #F7A501 琥珀金配深黑字和厚实按压底边，链接和重点用 #F54E00 亮橙，辅助色 #1D4AFF 钴蓝，IBM Plex Sans + Mono 字体，标签 4px / 按钮 6px / 窗口卡片 8px 圆角，带复古桌面窗口触感与独立开发者个性。
```

## CSS Design Tokens

```css
:root {
  --bg-linen: #EEEFE9;
  --cta-gold: #F7A501;
  --link-orange: #F54E00;
  --accent-cobalt: #1D4AFF;
  --text-ink: #151515;
  --radius-tag: 4px;
  --radius-btn: 6px;
  --radius-window: 8px;
  --radius-pill: 999px;
  --space-rhythm: 24px;
  --font-sans: "IBM Plex Sans", -apple-system, sans-serif;
  --font-mono: "IBM Plex Mono", ui-monospace, monospace;
}
```

## 来源参考

- `posthog.com` · Brands with Taste
