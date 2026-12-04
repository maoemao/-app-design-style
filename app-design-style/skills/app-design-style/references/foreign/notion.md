# Notion - Blank Page & Ink + Paper

> **核心理念**：Blank Page、Ink + Paper、Warm Black，把界面退让给用户的文档与思考。

## 适用产品

- 知识库、笔记软件、Wiki、在线文档与轻量数据库
- 内容写作工具、极简个人主页

## 色板与占比 (62 · 20 · 14 · 4)

| 角色 | 名称 | 色值 | 用途说明 |
| --- | --- | --- | --- |
| Page (`BG-0`) | Pure | `#FFFFFF` | 主文档空白画布 |
| Sidebar (`BG-1`) | Cream | `#F7F6F3` | 侧边栏、浅米灰 Callout 背景 |
| Ink (`AAA`) | Warm Ink | `#37352F` | 暖黑色正文与标题，长时间阅读不刺眼 |
| Action (`AA`) | Notion Blue | `#0075DE` | 仅占 4% 的关键操作与链接高亮 |

## 字体与排版层级 (`Notion Inter + Serif`)

- **Display H1**：`64px / 700`，字距 `-0.04em`
- **Editorial Serif**：`28px / 500` (Serif 模式)
- **Document Body**：`16px / 400`，行高 `1.55`
- **Inline Code**：`13px / 400`

## 形体与间距 (Base 4px，主节奏 24px)

- **按钮风格**：Primary (Warm Ink) / Accent (Notion Blue) / Subtle (Cream)
- **圆角**：Block `4px`、Button `6px`、Callout `10px`、Tag `999px`
- **品牌 DNA**：Quiet · Minimal · Light · Balanced

## 必做与避坑

- **必做**：纯白主画布配 `#F7F6F3` 暖灰侧边栏，所有深色文字统一用 `#37352F` 暖黑而非纯黑 `#000000`。
- **避坑**：蓝色 `#0075DE` 极度克制（约 4%），不要用重阴影和花哨卡片装饰打断阅读流。

## 喂给 AI 的风格指令

```text
参考 Notion：#FFFFFF 纯白主画布配 #F7F6F3 暖灰侧边栏，正文和主按钮用 #37352F 暖黑，蓝色 #0075DE 仅占极少比例用于关键链接与按钮，Inter + 可选衬线体，圆角块 4px / 按钮 6px / 提示框 10px，极简无干扰。
```

## CSS Design Tokens

```css
:root {
  --bg-page: #FFFFFF;
  --bg-sidebar: #F7F6F3;
  --text-ink: #37352F;
  --accent-blue: #0075DE;
  --radius-block: 4px;
  --radius-btn: 6px;
  --radius-callout: 10px;
  --radius-tag: 999px;
  --space-rhythm: 24px;
  --font-sans: "Inter", -apple-system, sans-serif;
  --font-serif: Georgia, "Times New Roman", serif;
}
```

## 来源参考

- `notion.so` · Brands with Taste
