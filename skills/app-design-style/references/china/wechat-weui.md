# 01 / 微信 WeChat (WeUI) - 克制绿

> **核心理念**：灰底白卡，绿色只留给“确定”那一下。

## 适用产品

- 小程序、轻量工具、表单页
- 支付结果页、账单详情、设置与个人中心

## 色板与占比

| 角色 | 色值 | 用途说明 |
| --- | --- | --- |
| 页面灰底 (`BG-0`) | `#EDEDED` | 全局页面背景，衬托白色分组卡片 |
| 卡片白底 | `#FFFFFF` | 表单分组、列表单元格、内容区块 |
| 正文 (`FG-0`) | `rgba(0, 0, 0, 0.9)` | 标题、主要文本、关键数值 |
| 品牌绿 (`BRAND`) | `#07C160` | 全页唯一主操作按钮、成功状态图标 |
| 链接蓝 (`LINK`) | `#576B95` | 文本链接、用户昵称、次级跳转入口 |

## 字体与形体参数

- **字体**：`system-ui, -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif`
- **主按钮**：`8px` 圆角，`17px` 字号，`500` 字重
- **层次手法**：灰底分组 + 白卡列表，不依赖阴影和渐变

## 必做与避坑

- **必做**：一屏只放一个绿色实心主按钮（`17px`、`500` 字重、`8px` 圆角），其余按钮使用浅灰底。
- **避坑**：不拿绿色做装饰和大面积背景；昵称、文字链接一律使用 `#576B95`；不加投影和渐变。

## 喂给 AI 的风格指令

```text
参考微信 WeUI：#EDEDED 灰底配白色分组卡片，正文 rgba(0,0,0,.9)，全页唯一的主按钮用 #07C160、8px 圆角、17px 字号，链接和昵称用 #576B95，不加阴影和渐变。
```

## CSS Design Tokens

```css
:root {
  --bg-page: #EDEDED;
  --bg-card: #FFFFFF;
  --bg-btn-secondary: #F2F2F2;
  --text-primary: rgba(0, 0, 0, 0.9);
  --text-secondary: rgba(0, 0, 0, 0.55);
  --brand-primary: #07C160;
  --link-color: #576B95;
  --radius-btn: 8px;
  --radius-card: 8px;
  --font-sans: system-ui, -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif;
}
```

## 来源参考

- `npm weui@2` (WeUI v2.6.26 官方 CSS 变量)
- 卡片整理参考：`@qianshuixia2026`
