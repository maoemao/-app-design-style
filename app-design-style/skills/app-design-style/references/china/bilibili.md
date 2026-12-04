# 06 / 哔哩哔哩 bilibili - 双色弹幕

> **核心理念**：蓝色负责交互，粉色只给品牌时刻。

## 适用产品

- 视频社区、创作者内容平台、课程视频站
- 聚合媒资库、年轻化社区频道页

## 色板与占比

| 角色 | 色值 | 用途说明 |
| --- | --- | --- |
| 白底 | `#FFFFFF` | 主内容背景 |
| 灰色分区 | `#F1F2F3` | 搜索框、标签底色、分区灰底 |
| 正文 | `#18191C` | 视频标题、核心正文 |
| 次要文字 | `#61666D` | 副标题、分类项、辅助说明 |
| 辅助文字 | `#9499A0` | UP 主名、发布日期、弱化元信息 |
| B站蓝 (交互) | `#00AEEC` | 投稿按钮、Tab 选中态、日常链接与交互控件 |
| B站粉 (品牌) | `#FF6699` | 大会员角标、会员 Banner、品牌情绪亮点 |

## 字体与形体参数

- **字体**：`"HarmonyOS_Regular", "HarmonyOS_Medium", "PingFang SC", -apple-system, sans-serif`
- **圆角**：视频封面 `8px`，按钮 `6px`
- **层次手法**：16:9 封面 + 底部渐变叠层信息

## 必做与避坑

- **必做**：封面严格采用 `16:9` 比例、`8px` 圆角，播放量、弹幕数和时长做成底部暗色渐变角标叠在封面图上。
- **避坑**：粉色只给大会员、品牌和情绪点；日常按钮、链接和选中态统一用 `#00AEEC` 蓝色。

## 喂给 AI 的风格指令

```text
参考 B站：白底配 #F1F2F3 灰色分区，正文 #18191C、次要 #61666D、辅助 #9499A0，交互和链接用 #00AEEC，大会员等品牌时刻用 #FF6699，16:9 封面 8px 圆角，字体 HarmonyOS_Regular / HarmonyOS_Medium。
```

## CSS Design Tokens

```css
:root {
  --bg-page: #FFFFFF;
  --bg-subtle: #F1F2F3;
  --text-primary: #18191C;
  --text-secondary: #61666D;
  --text-tertiary: #9499A0;
  --color-interactive: #00AEEC;
  --color-brand-pink: #FF6699;
  --radius-cover: 8px;
  --radius-btn: 6px;
  --font-sans: "HarmonyOS_Regular", "HarmonyOS_Medium", "PingFang SC", -apple-system, sans-serif;
}
```

## 来源参考

- `bilibili.com` 线上 CSS (`#00aeec / #ff6699`)
- 卡片整理参考：`@qianshuixia2026`
