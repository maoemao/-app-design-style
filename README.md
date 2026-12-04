# app-design-style

一套收录 **24 款海内外标杆 App 设计规范** 的 Agent Skill（10 套国内大厂 + 14 套海外精品），帮助你在启动新项目或使用 AI 编写前端界面时快速敲定视觉风格、一键生成项目级 `DESIGN.md` 与设计 Token，告别千篇一律的“紫蓝渐变 + 大圆角” AI 味。

兼容 **Claude Code / Cursor / Gemini / Codex / OpenCode** 等支持标准 Agent Skills (`SKILL.md`) 的主流开发工具。

## 为什么做这个 Skill？

让 AI 直接写页面时，最常见的问题不是代码跑不通，而是界面一眼看出“AI 味”——缺少克制的色彩比例、随手加渐变和厚阴影、所有卡片都用大圆角。

安装这套 Skill 后，你可以：

- **按产品场景自动匹配风格**：告诉 AI 你要做什么产品，它会自动从 24 套规范里推荐最契合的 2 套方案。
- **直接生成项目级 `DESIGN.md`**：自动写入精确色值、字体层级、圆角间距、以及最重要的 **必做与避坑规则**，让后续编码始终保持视觉统一。
- **一键输出代码 Token**：按你的技术栈输出 CSS 变量 (`:root`) 或 Tailwind v4 `@theme` 配置。
- **原图与文档双直达**：每套风格都同时提供原始视觉参考卡片和结构化 Markdown 规范，方便人类看图选型、AI 读文档落地。

## 收录的 24 套设计规范

### 国内大厂（10 套）

| 序号 | App 风格 | 色彩标签 | 核心调性 | 适用场景 | 规范文档 | 原图设计稿 |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | **微信 WeUI** | 克制绿 `#07C160` | 灰底白卡，绿色只留给“确定”那一下 | 小程序、支付、表单、轻量工具 | [查看规范](skills/app-design-style/references/china/wechat-weui.md) | [查看原图](source-cards/china/01-wechat-weui.png) |
| 02 | **小红书** | 笔记红 `#FF2442` | 白底双列瀑布流，红色只给发布与选中态 | 内容社区、种草、图文瀑布流 | [查看规范](skills/app-design-style/references/china/xiaohongshu.md) | [查看原图](source-cards/china/02-xiaohongshu.jpg) |
| 03 | **抖音** | 沉浸黑 `#161823` | 内容铺满全屏，UI 退到半透明边上 | 短视频、直播、全屏沉浸流 | [查看规范](skills/app-design-style/references/china/douyin.md) | [查看原图](source-cards/china/03-douyin.jpg) |
| 04 | **飞书** | 效率蓝 `#3370FF` | 白底细线，蓝色只标“可以点”的地方 | 协同办公、文档、SaaS 后台 | [查看规范](skills/app-design-style/references/china/feishu.md) | [查看原图](source-cards/china/04-feishu.jpg) |
| 05 | **美团** | 外卖黄 `#FFD100` | 黄色按钮配深色字，一眼找到下单入口 | 本地生活、外卖、点单结算页 | [查看规范](skills/app-design-style/references/china/meituan.md) | [查看原图](source-cards/china/05-meituan.jpg) |
| 06 | **哔哩哔哩** | 蓝粉双色 `#00AEEC` / `#FF6699` | 蓝色负责日常交互，粉色只给品牌时刻 | 视频社区、创作者内容平台 | [查看规范](skills/app-design-style/references/china/bilibili.md) | [查看原图](source-cards/china/06-bilibili.jpg) |
| 07 | **淘宝** | 促销橙 `#FF5000` | 价格视觉最大，橙色把视线拉向“买” | 电商、商品卡、促销活动页 | [查看规范](skills/app-design-style/references/china/taobao.md) | [查看原图](source-cards/china/07-taobao.jpg) |
| 08 | **知乎** | 问答蓝 `#1772F6` | 文字是主角，蓝色只做赞同与关注 | 问答、长文专栏、博客与知识社区 | [查看规范](skills/app-design-style/references/china/zhihu.md) | [查看原图](source-cards/china/08-zhihu.jpg) |
| 09 | **网易云音乐** | 网易红 `#C20C0C` | 黑色顶栏配浅灰内容区，红色只标正在播放 | 音乐播放器、歌单、高密度列表页 | [查看规范](skills/app-design-style/references/china/netease-music.md) | [查看原图](source-cards/china/09-netease-music.jpg) |
| 10 | **支付宝** | 信任蓝 `#1677FF` | 首屏蓝底四宫格，警示红只用于风险报错 | 金融、支付、账单、工具小程序 | [查看规范](skills/app-design-style/references/china/alipay-antd-mobile.md) | [查看原图](source-cards/china/10-alipay-antd-mobile.png) |

### 海外精品（14 套）

| 序号 | App 风格 | 核心色板 | 风格关键词 | 适用场景 | 规范文档 | 原图设计稿 |
| --- | --- | --- | --- | --- | --- | --- |
| 11 | **Linear** | `#08090A` / `#15171C` / `#5E6AD2` | 1px 细边 · 510 字重 · 暗色原生 | 开发者工具、暗色 SaaS、任务追踪 | [查看规范](skills/app-design-style/references/foreign/linear.md) | [查看原图](source-cards/foreign/01-linear.jpg) |
| 12 | **Stripe** | `#F6F9FC` / `#0A2540` / `#635BFF` | 斜向网格 · 精致阴影 · API 质感 | 支付金融、开发者文档、高端 B2B | [查看规范](skills/app-design-style/references/foreign/stripe.md) | [查看原图](source-cards/foreign/02-stripe.jpg) |
| 13 | **Notion** | `#FFFFFF` / `#F7F6F3` / `#37352F` | 空白画布 · 暖黑墨水 · 4% 克制蓝 | 知识库、笔记软件、在线文档 | [查看规范](skills/app-design-style/references/foreign/notion.md) | [查看原图](source-cards/foreign/03-notion.jpg) |
| 14 | **Anthropic** | `#FAF9F5` / `#141413` / `#D97757` | 暖纸底色 · 衬线书卷气 · 陶土点缀 | AI 助手、研究出版、人文长文官网 | [查看规范](skills/app-design-style/references/foreign/anthropic.md) | [查看原图](source-cards/foreign/04-anthropic.jpg) |
| 15 | **Mercury** | `#171721` / `#5266EB` / `#EDEDF3` | 深夜蓝黑 · 轻量衬线 · 胶囊操作 | 数字银行、资产看板、高端暗色金融 | [查看规范](skills/app-design-style/references/foreign/mercury.md) | [查看原图](source-cards/foreign/05-mercury.jpg) |
| 16 | **Ramp** | `#FDFDFC` / `#1A1919` / `#E4F222` | 轻量 400 字重 · 8% 荧光黄 · 双色标题 | 企业费控、财务账本、数据表格 | [查看规范](skills/app-design-style/references/foreign/ramp.md) | [查看原图](source-cards/foreign/06-ramp.jpg) |
| 17 | **PostHog** | `#EEEFE9` / `#F7A501` / `#F54E00` | 反大厂刻板 · 复古窗口 · 按压触感 | 开源项目、数据分析、独立开发者产品 | [查看规范](skills/app-design-style/references/foreign/posthog.md) | [查看原图](source-cards/foreign/07-posthog.jpg) |
| 18 | **Lovable** | `#FCFBF8` / `#1C1C1C` / `#FF0178` | 暖白纸底 · 霓虹心形渐变 · 创造力 | AI 应用构建器、无代码与创作者工具 | [查看规范](skills/app-design-style/references/foreign/lovable.md) | [查看原图](source-cards/foreign/08-lovable.jpg) |
| 19 | **Whop** | `#EAE8E3` / `#141414` / `#FA4616` | 零渐变 · 超粗紧字距 · 朱砂红高对比 | 数字商品市场、社群变现、高转化落地页 | [查看规范](skills/app-design-style/references/foreign/whop.md) | [查看原图](source-cards/foreign/09-whop.jpg) |
| 20 | **Granola** | `#F7F7F2` / `#292929` / `#B2C248` | 燕麦纸底 · 自然橄榄绿 · 温和笔记 | AI 会议纪要、个人日记、生活方式应用 | [查看规范](skills/app-design-style/references/foreign/granola.md) | [查看原图](source-cards/foreign/10-granola.jpg) |
| 21 | **Grok Build** | `#11100C` / `#1F1C15` / `#F5F3EE` | 浓缩咖啡暖暗底 · 骨白按钮 · 三字体 | AI IDE、终端 TUI 工具、匠心开发产品 | [查看规范](skills/app-design-style/references/foreign/grok-build.md) | [查看原图](source-cards/foreign/11-grok-build.jpg) |
| 22 | **Wispr Flow** | `#FCFBF5` / `#FAF6D9` / `#E7E1FA` | 奶油黄 + 淡丁香紫 · 流式大圆角 | 语音 AI、听写工具、轻柔创意笔记本 | [查看规范](skills/app-design-style/references/foreign/wispr-flow.md) | [查看原图](source-cards/foreign/12-wispr-flow.jpg) |
| 23 | **Clay** | `#FFFAF0` / `#1A3A3A` / `#FF4D8B` | 暖奶油底 · 深青锚点 · 活泼大色块 | 数据工作流、增长营销、创意型 SaaS | [查看规范](skills/app-design-style/references/foreign/clay.md) | [查看原图](source-cards/foreign/13-clay.jpg) |
| 24 | **HQ** | `#0B0B0E` / `#4F46E5` / `#A855F7` | 黑曜石极简暗底 · 光谱按钮 · CLI 原生 | 云基础设施、CLI 工具、开发者平台 | [查看规范](skills/app-design-style/references/foreign/hq.md) | [查看原图](source-cards/foreign/14-hq.jpg) |

## 快速安装

### 方式一：一行命令安装（推荐）

```bash
npx skills add maoemao/-app-design-style
```

### 方式二：手动复制到本地 Skill 目录

克隆本仓库后，将 `skills/app-design-style` 复制到你所用工具的 skills 目录即可：

- **Claude Code**：`~/.claude/skills/app-design-style`（全局）或项目内 `.claude/skills/app-design-style`
- **Cursor**：项目内 `.cursor/skills/app-design-style`
- **Codex**：`~/.codex/skills/app-design-style`

## 使用示例

安装完成后，直接用自然语言和 AI 对话即可触发：

- **让 AI 帮你选型**
  > “我要做一个面向独立开发者的个人财务记账工具，帮我从国内外 App 风格里推荐 2 套最合适的方案，并生成 `DESIGN.md`。”

- **指定风格生成设计规范与 Token**
  > “参考飞书的效率蓝风格，帮我在项目根目录生成 `DESIGN.md` 和 Tailwind v4 的 `@theme` 变量。”
  > “参考 Anthropic 的暖纸书卷风，给我一套适合个人技术博客的 CSS 变量。”

- **直接按规范写界面**
  > “严格按照 Linear 的暗色工程规范，帮我实现一个任务列表和筛选栏组件。”

## 目录结构

```text
.
├── .gitignore
├── LICENSE
├── README.md
├── skills/
│   └── app-design-style/
│       ├── SKILL.md
│       └── references/
│           ├── china/          # 10 套国内大厂 App 规范 (.md)
│           └── foreign/        # 14 套海外精品 App 规范 (.md)
└── source-cards/
    ├── china/                  # 10 张国内大厂原图设计稿
    └── foreign/                # 14 张海外精品原图设计稿
```

## 致谢与声明

- 本仓库中的色值、字体层级、圆角与间距参数均基于公开线上 CSS、开源组件库及设计系统拆解整理，非官方品牌规范，仅供个人学习与项目视觉参考。
- 国内 10 套大厂卡片整理参考致谢 `@qianshuixia2026`；海外 14 套品牌系统参考致谢 `Brands with Taste`。
- 本项目基于 [MIT License](LICENSE) 开源。
