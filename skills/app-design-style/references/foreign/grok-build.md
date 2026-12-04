# Grok Build - Warm Dark & 3-Font Craft

> **核心理念**：Warm Dark、Oklab Borders、3-Font System，浓缩咖啡暖暗底配骨白文字与三字体精致工程质感。

## 适用产品

- AI IDE、终端/TUI 工具、代码 Agent 工作台
- 匠心暗色开发者产品、技术叙事与设计工程网站

## 色板与占比 (54 · 24 · 14 · 8)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Canvas (`WARM`) | Espresso | `#11100C` | 浓缩咖啡暖深黑底色（非冷蓝黑） |
| Panel (`OKLAB`) | Umber | `#1F1C15` | 焦褐暗色面板、窗口与次级表面 |
| Ink (`AAA`) | Bone | `#F5F3EE` | 骨白色主标题、正文与高对比主按钮 |
| Border (`TINT`) | Warm Taupe | `#C7B299` | 暖灰褐色微弱边框、分隔与点缀 |

## 字体与排版层级 (`Gothic + Serif + Mono`)

- **Display H1**：`58px / 600`，字距 `-0.04em` (Gothic)
- **Editorial Serif**：`26px / 400` (Story voice 叙事副标题)
- **IDE Body**：`14px / 400`，行高 `1.50` (Gothic)
- **TUI Mono**：`12px / 400` (`Berkeley Mono`)

## 形体与间距 (Base 4px，主节奏 24px)

- **按钮风格**：Primary (Bone 骨白实心配深字) / Surface (Umber) / Ghost
- **圆角**：Code `4px`、Button `7px`、Window `10px`、Pill `999px`
- **品牌 DNA**：Quiet · Crafted · Warm Dark

## 必做与避坑

- **必做**：用暖色系暗底（`#11100C` / `#1F1C15`）替代传统冷蓝黑；善用无衬线 + 衬线叙事 + 等宽终端三字体组合。
- **避坑**：不要引入高饱和霓虹色或刺眼荧光渐变，用 `#F5F3EE` 骨白按钮和 `#C7B299` 暖褐边框形成克制高级感。

## 喂给 AI 的风格指令

```text
参考 Grok Build：#11100C 暖深咖底配 #1F1C15 面板，文字与主按钮用 #F5F3EE 骨白，微边框用 #C7B299 暖褐，三字体体系（Gothic 主界面 + Editorial Serif 叙事 + Berkeley Mono 终端），Code 4px / 按钮 7px / 窗口 10px 圆角，克制匠心暖暗色。
```

## CSS Design Tokens

```css
:root {
  --bg-espresso: #11100C;
  --bg-panel: #1F1C15;
  --text-bone: #F5F3EE;
  --border-taupe: #C7B299;
  --radius-code: 4px;
  --radius-btn: 7px;
  --radius-window: 10px;
  --radius-pill: 999px;
  --space-rhythm: 24px;
  --font-sans: "Inter", -apple-system, sans-serif;
  --font-serif: Georgia, serif;
  --font-mono: "Berkeley Mono", ui-monospace, monospace;
}
```

## 来源参考

- `ex-cursor` (Grok Build) · Brands with Taste
