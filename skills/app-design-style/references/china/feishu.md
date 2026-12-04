# 04 / 飞书 Feishu / Lark - 效率蓝

> **核心理念**：白底细线，蓝色只标“可以点”的地方。

## 适用产品

- 协同办公、在线文档、任务与项目管理系统
- SaaS 工具、中后台管理界面、高密度工作台

## 色板与占比

| 角色 | 色值 | 用途说明 |
| --- | --- | --- |
| 白底 | `#FFFFFF` | 主工作区、文档与列表内容底色 |
| 浅灰分区 | `#F5F6F7` | 侧边栏、区块背景、日程卡片底色 |
| 正文 | `#1F2329` | 标题、主要业务信息 |
| 次要文字 | `#646A73` | 描述、摘要、副标题 |
| 辅助文字 | `#8F959E` | 时间戳、占位符、已完成状态弱化文字 |
| 主色 (按钮/链接) | `#3370FF` | 主操作按钮、链接、选中下划线、勾选框 |
| 1px 分割线 | `#DEE0E3` | 区块与列表行之间的细线分隔 |

## 字体与形体参数

- **字体**：`"PingFang SC", -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif`
- **圆角**：`4px / 6px / 8px` 小圆角体系
- **层次手法**：细线分区 + 三级灰字

## 必做与避坑

- **必做**：文字使用三级灰 `#1F2329` / `#646A73` / `#8F959E` 分主次，区块之间用 `1px #DEE0E3` 细线分隔。
- **避坑**：蓝色不做装饰色，只给按钮、链接和选中态；信息密度可以偏高，但对齐必须严格（整体左对齐）。

## 喂给 AI 的风格指令

```text
参考飞书：白底加 #F5F6F7 浅灰分区，正文 #1F2329、次要 #646A73、辅助 #8F959E，1px #DEE0E3 分割线，主按钮和链接用 #3370FF，4 到 8px 小圆角，信息密度偏高、左对齐。
```

## CSS Design Tokens

```css
:root {
  --bg-page: #FFFFFF;
  --bg-subtle: #F5F6F7;
  --text-primary: #1F2329;
  --text-secondary: #646A73;
  --text-tertiary: #8F959E;
  --brand-primary: #3370FF;
  --border-hairline: #DEE0E3;
  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;
  --font-sans: "PingFang SC", -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif;
}
```

## 来源参考

- `feishu.cn` 线上 CSS (`#3370ff / #1f2329`)
- 卡片整理参考：`@qianshuixia2026`
