# 07 / 淘宝 Taobao - 促销橙

> **核心理念**：价格最大，橙色把视线拉到“买”。

## 适用产品

- 电商平台、商品瀑布流/双列卡片、商城首页
- 促销活动页、比价与好物推荐页

## 色板与占比

| 角色 | 色值 | 用途说明 |
| --- | --- | --- |
| 浅灰底 | `#F5F5F5` | 全局页面底色 |
| 卡片白 | `#FFFFFF` | 无描边商品卡片底色 |
| 正文 (`primary-color`) | `#1F1F1F` | 商品标题与主要文案 |
| 次要文字 | `#7A7A7A` | 付款人数、补充说明 |
| 淘宝橙 (`theme-color`) | `#FF5000` | 商品价格、搜索/购买主按钮、核心促转化强调 |
| 浅橙衬底 | `#FFF1EB` | 包邮、立减、免息等优惠标签底色 |

## 字体与形体参数

- **字体**：中文 `"PingFang SC", -apple-system, sans-serif`，价格数字单独使用 `"Inter V", "Inter", sans-serif`
- **圆角**：商品卡片 `8px`，大卡/搜索容器 `12px`
- **层次手法**：灰底白卡 + 价格最大

## 必做与避坑

- **必做**：价格用 `#FF5000` 橙色加粗大字，`¥` 符号和小数部分缩小一号，数字单独使用 `Inter V` 字体。
- **避坑**：商品卡不加描边；橙色衬底只用 `#FFF1EB` 这类浅色，不铺整块大面积饱和橙底。

## 喂给 AI 的风格指令

```text
参考淘宝：#F5F5F5 灰底白色商品卡，8 到 12px 圆角，正文 #1F1F1F、次要 #7A7A7A，价格和购买按钮用 #FF5000 加粗放大，¥ 符号缩小，数字用 Inter V，优惠标签用 #FFF1EB 浅橙衬底。
```

## CSS Design Tokens

```css
:root {
  --bg-page: #F5F5F5;
  --bg-card: #FFFFFF;
  --text-primary: #1F1F1F;
  --text-secondary: #7A7A7A;
  --brand-primary: #FF5000;
  --brand-tint: #FFF1EB;
  --radius-card: 8px;
  --radius-panel: 12px;
  --font-sans: "PingFang SC", -apple-system, sans-serif;
  --font-numeric: "Inter V", "Inter", tabular-nums, sans-serif;
}
```

## 来源参考

- `taobao.com` 线上 CSS (`--tbpc-primary-theme-color: #ff5000`)
- 卡片整理参考：`@qianshuixia2026`
