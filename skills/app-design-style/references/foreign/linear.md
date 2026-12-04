# Linear - Dark Native Engineering

> **核心理念**：Hairline 1px、Weight 510、Dark Native，极致精密的暗色工程工具美学。

## 适用产品

- 开发者工具、项目管理与 Issue Tracker、AI Coding 控制台
- 快捷键驱动的高效暗色 SaaS 工作台

## 色板与占比 (52 · 24 · 14 · 10)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Void (`BG-0`) | Obsidian | `#08090A` | 全局极深底色 |
| Panel (`BG-1`) | Elevated | `#15171C` | 浮层面板、侧边栏、卡片容器 |
| Accent (`AA`) | Indigo | `#5E6AD2` | 主操作按钮、焦点状态、关键交互高亮 |
| Ink (`AAA`) | Mercury | `#F7F8F8` | 主标题与高对比正文 |

## 字体与排版层级 (`Inter Var + Berkeley Mono`)

- **Display H1**：`56px / 590`，字距 `-0.04em`
- **Section Heading**：`24px / 510`，字距 `-0.03em`
- **Interface Body**：`14px / 400`，行高 `1.50`
- **Meta / Mono**：`11px / 400`，字距 `+0.06em`

## 形体与间距 (Base 4px，主节奏 24px)

- **按钮风格**：Primary (Indigo) / Glass / Ghost
- **圆角**：Keycap `4px`、Button `7px`、Panel `12px`、Pill `999px`
- **品牌 DNA**：Quiet · Engineered · Dark · Sharp

## 必做与避坑

- **必做**：用 `1px` 极细微弱边框与 `#08090A` / `#15171C` 微小明度差建立层级；使用 `510` / `590` 精细字重。
- **避坑**：不要用高饱和大渐变或厚重投影；Indigo `#5E6AD2` 占比控制在 10% 左右。

## 喂给 AI 的风格指令

```text
参考 Linear：#08090A 极深底配 #15171C 面板，文字 #F7F8F8，主操作用 #5E6AD2 Indigo，1px 极细微边框，Inter Var + Berkeley Mono 字体（标题 510-590 字重、紧字距 -0.04em），圆角 Keycap 4px / 按钮 7px / 面板 12px，整体克制精密。
```

## CSS Design Tokens

```css
:root {
  --bg-void: #08090A;
  --bg-panel: #15171C;
  --accent-indigo: #5E6AD2;
  --text-ink: #F7F8F8;
  --radius-keycap: 4px;
  --radius-btn: 7px;
  --radius-panel: 12px;
  --radius-pill: 999px;
  --space-rhythm: 24px;
  --font-sans: "Inter Variable", "Inter", -apple-system, sans-serif;
  --font-mono: "Berkeley Mono", ui-monospace, monospace;
}
```

## 来源参考

- `linear.app` · Brands with Taste
