# 10 / 支付宝 Alipay (Ant Design Mobile) - 信任蓝

> **核心理念**：蓝色宫格，一眼找到“扫一扫”。

## 适用产品

- 金融、支付、钱包、资产看板、账单提醒
- 生活缴费、政务与多入口工具小程序

## 色板与占比

| 角色 | 色值 | 用途说明 |
| --- | --- | --- |
| 浅灰底 (`color-box`) | `#F5F5F5` | 全局页面背景 |
| 卡片白 | `#FFFFFF` | 宫格服务卡、账单提醒卡、资产展示卡 |
| 正文 (`color-text`) | `#333333` | 标题、金额数字、核心功能名 |
| 弱文字 | `#999999` | 说明文案、截止日期、二级提示 |
| 主色 (`color-primary`) | `#1677FF` | 首屏顶部蓝底入口区、去缴费等主操作按钮 |
| 警示红 (`color-danger`) | `#FF3141` | 待缴红点、风险提示、欠费与报错状态 |

## 字体与形体参数

- **字体**：系统字体栈，优先 `"PingFang SC", -apple-system, BlinkMacSystemFont, sans-serif`
- **圆角**：严格限定 `4px / 8px / 12px` 三档
- **层次手法**：首屏蓝色宫格入口 + 下方浅灰底白卡分组

## 必做与避坑

- **必做**：首屏用 `#1677FF` 蓝底放 4 个核心高频入口，下方接白色宫格与分组卡；金额和余额使用大号加粗数字。
- **避坑**：红色 `#FF3141` 只用于风险、欠费和报错，绝不当促销色使用；圆角只用 `4 / 8 / 12px` 三档。

## 喂给 AI 的风格指令

```text
参考支付宝 (Ant Design Mobile)：#F5F5F5 浅灰底白卡分组，正文 #333333、弱文字 #999999，主色 #1677FF 用于首屏入口和主按钮，风险和错误才用 #FF3141，圆角只用 4 / 8 / 12px 三档。
```

## CSS Design Tokens

```css
:root {
  --bg-page: #F5F5F5;
  --bg-card: #FFFFFF;
  --text-primary: #333333;
  --text-weak: #999999;
  --brand-primary: #1677FF;
  --color-danger: #FF3141;
  --radius-sm: 4px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --font-sans: "PingFang SC", -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif;
}
```

## 来源参考

- `npm antd-mobile@5` (`--adm-color-primary: #1677ff`)
- 卡片整理参考：`@qianshuixia2026`
