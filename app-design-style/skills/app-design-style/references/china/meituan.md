# 05 / 美团 Meituan - 外卖黄

> **核心理念**：黄色按钮配深色字，一眼就知道在哪下单。

## 适用产品

- 本地生活、外卖点餐、即时零售
- 预约下单、门店详情、购物车结算页

## 色板与占比

| 角色 | 色值 | 用途说明 |
| --- | --- | --- |
| 浅灰底 | `#F7F8F9` | 页面整体背景 |
| 卡片白 | `#FFFFFF` | 商家信息卡、商品列表卡 |
| 墨黑正文 | `#111925` | 标题、正文、价格数字、黄色按钮上的文字、底部结算栏底色 |
| 美团黄 (`primary`) | `#FFD100` | 顶部品牌区、加购“+”按钮、去结算主按钮 |

## 字体与形体参数

- **字体**：`"PingFang SC", "MTTiJ", -apple-system, sans-serif`
- **圆角**：按钮 `6px`，大卡 `16px`
- **层次手法**：白卡浮在浅灰底上，底部深色结算栏配高亮黄色 CTA

## 必做与避坑

- **必做**：黄色按钮上的文字一律用 `#111925` 深色；价格和满减优惠标签加粗放大突出。
- **避坑**：黄底绝不配白字（对比度不足）；黄色也不用于正文文字和细线边框。

## 喂给 AI 的风格指令

```text
参考美团：#F7F8F9 浅灰底上放白色卡片，正文 #111925，主按钮用 #FFD100 配 #111925 深色文字（不要白字），按钮 6px、大卡 16px 圆角，价格和优惠信息加粗突出。
```

## CSS Design Tokens

```css
:root {
  --bg-page: #F7F8F9;
  --bg-card: #FFFFFF;
  --bg-checkout-bar: #111925;
  --text-primary: #111925;
  --text-secondary: #666666;
  --brand-primary: #FFD100;
  --text-on-brand: #111925;
  --radius-btn: 6px;
  --radius-card: 16px;
  --font-sans: "PingFang SC", "MTTiJ", -apple-system, sans-serif;
}
```

## 来源参考

- `meituan.com` 线上 CSS (`#ffd100 / #111925`)
- 卡片整理参考：`@qianshuixia2026`
