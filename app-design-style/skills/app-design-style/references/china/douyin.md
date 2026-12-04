# 03 / 抖音 Douyin - 沉浸黑

> **核心理念**：内容铺满全屏，UI 退到半透明的边上。

## 适用产品

- 短视频、直播、竖屏全屏媒体流
- 夜间沉浸式消费产品、视觉主导的创意展示页

## 色板与占比

| 角色 | 色值 | 用途说明 |
| --- | --- | --- |
| 沉浸底色 | `#161823` | 全局深色背景，减少视觉边框感 |
| 浮层卡片 | `#252632` | 评论抽屉、弹窗面板、信息卡片 |
| 品牌红 (`--color-primary`) | `#FE2C55` | 关注、点赞激活态、核心主操作按钮 |
| 热度高亮 | `#FACE15` | 热榜标签、榜单排名、高光徽章 |
| 文字两级 | `#FFFFFF` / `rgba(255, 255, 255, 0.6)` | 主标题与正文用纯白，次要说明与数字用 60% 透明白 |

## 字体与形体参数

- **字体**：`"PingFang SC", "DFPKingGothicGB-Regular", -apple-system, sans-serif`
- **圆角**：标签 `4px`，浮层卡片 `12px`
- **层次手法**：全屏内容 + 半透明浮层控件

## 必做与避坑

- **必做**：画面铺满全屏，文字和右侧互动按钮直接浮在内容上，次要信息使用 60% 透明度的白色。
- **避坑**：红色只给关注、点赞和主操作；只有热度、榜单标记才使用 `#FACE15` 黄色。

## 喂给 AI 的风格指令

```text
参考抖音：#161823 深色沉浸底，内容全屏铺满，浮层卡片用 #252632，文字用白色和 60% 透明白两级，主操作用 #FE2C55，热度和榜单标记用 #FACE15，标签 4px、卡片 12px 圆角。
```

## CSS Design Tokens

```css
:root {
  --bg-immersive: #161823;
  --bg-surface: #252632;
  --text-primary: #FFFFFF;
  --text-secondary: rgba(255, 255, 255, 0.6);
  --brand-primary: #FE2C55;
  --accent-hot: #FACE15;
  --radius-tag: 4px;
  --radius-card: 12px;
  --font-sans: "PingFang SC", "DFPKingGothicGB-Regular", -apple-system, sans-serif;
}
```

## 来源参考

- `douyin.com` 线上 CSS (`--color-primary: #fe2c55`)
- 卡片整理参考：`@qianshuixia2026`
