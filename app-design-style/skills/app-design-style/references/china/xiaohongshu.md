# 02 / 小红书 REDnote - 笔记红

> **核心理念**：白底双列瀑布流，红色只留给发布键和选中态。

## 适用产品

- 内容社区、图文种草、灵感发现流
- 轻量社交平台、作品集与案例展示流

## 色板与占比

| 角色 | 色值 | 用途说明 |
| --- | --- | --- |
| 纯白底 | `#FFFFFF` | 全局背景与无边框图文卡片底色 |
| 正文 (`primary-label`) | `#333333` | 笔记标题、正文内容 |
| 品牌红 (`--primary`) | `#FF2442` | 发布按钮、关注按钮、点赞激活态、顶栏当前下划线 |
| 浅红衬底 (`--primary2`) | `#FFEDF0` | 标签与菜单选中态浅色背景 |

## 字体与形体参数

- **字体**：`"PingFang SC", -apple-system, BlinkMacSystemFont, sans-serif`
- **圆角**：胶囊按钮 `999px`，图文卡片 `12px`
- **层次手法**：大图封面 + 无边框卡片，靠留白和图文比例区分层级

## 必做与避坑

- **必做**：双列瀑布流，封面撑满卡片顶部，标题最多两行截断，作者头像昵称和点赞数放在卡片底部同一行。
- **避坑**：卡片不加描边和投影；红色不铺大面积底色，只给发布、关注按钮和选中态。

## 喂给 AI 的风格指令

```text
参考小红书：纯白底，双列瀑布流图文卡片，12px 圆角、无描边无投影，正文 #333333，关注和发布按钮用 #FF2442 胶囊（999px），选中态用 #FFEDF0 浅红衬底。
```

## CSS Design Tokens

```css
:root {
  --bg-page: #FFFFFF;
  --bg-card: #FFFFFF;
  --text-primary: #333333;
  --text-secondary: #999999;
  --brand-primary: #FF2442;
  --brand-primary-tint: #FFEDF0;
  --radius-card: 12px;
  --radius-pill: 999px;
  --font-sans: "PingFang SC", -apple-system, BlinkMacSystemFont, sans-serif;
}
```

## 来源参考

- 小红书网页版线上 CSS (`--primary: #ff2442`)
- 卡片整理参考：`@qianshuixia2026`
