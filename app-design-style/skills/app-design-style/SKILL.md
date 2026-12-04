---
name: app-design-style
description: Select and apply authentic UI design styles from 24 top-tier apps (10 Chinese apps: WeChat WeUI, Xiaohongshu, Douyin, Feishu, Meituan, Bilibili, Taobao, Zhihu, NetEase Cloud Music, Alipay Ant Design Mobile; plus 14 global apps: Linear, Stripe, Notion, Anthropic, Mercury, Ramp, PostHog, Lovable, Whop, Granola, Grok Build, Wispr Flow, Clay, HQ) to eliminate generic AI-looking UI and generate a project-ready DESIGN.md and design tokens. Use whenever the user wants to pick a UI style for a new project, apply a Chinese or global app aesthetic, create a DESIGN.md, remove "AI taste" (去AI味), or set up CSS/Tailwind color and typography tokens.
---

# App Design Style Selector (10 Chinese + 14 Global)

Select a proven app design language from 24 curated specs (10 Chinese top-tier apps + 14 global craft brands) and translate it into a concrete `DESIGN.md`, CSS variables, or Tailwind theme tokens so generated interfaces look intentional rather than generic.

## When to Use

- Starting a new web app, mini-program, mobile app, SaaS, AI tool, or dashboard and deciding on its visual style
- Asking to reference or clone the aesthetic of WeChat, Xiaohongshu, Douyin, Feishu, Meituan, Bilibili, Taobao, Zhihu, NetEase Cloud Music, Alipay, Linear, Stripe, Notion, Anthropic, Mercury, Ramp, PostHog, Lovable, Whop, Granola, Grok Build, Wispr Flow, Clay, or HQ
- Eliminating generic "AI taste" (purple-blue gradients, oversized border radii, cluttered shadows) by grounding the project in strict color, typography, spacing, and restraint rules
- Generating a project root `DESIGN.md` or design token file (`tokens.css` / Tailwind `@theme`) for Claude Code, Cursor, Gemini, or Codex

## Style Selection Matrix

### Part A: 10 Chinese Top-Tier Apps (`references/china/`)

| # | Style | Reference File | Palette Signature | Best-Fit Products | Core Restraint |
| --- | --- | --- | --- | --- | --- |
| 01 | 微信 WeChat (WeUI) | `references/china/wechat-weui.md` | `#EDEDED` gray + `#07C160` green | Mini-programs, payments, forms, utility tools | Only one primary green button per screen; no shadows or gradients |
| 02 | 小红书 REDnote | `references/china/xiaohongshu.md` | `#FFFFFF` white + `#FF2442` red | Content communities, lifestyle feeds, discovery | Borderless 2-column masonry; red only for publish/follow/active |
| 03 | 抖音 Douyin | `references/china/douyin.md` | `#161823` dark + `#FE2C55` red | Short video, live streaming, immersive media | Full-bleed media with translucent floating UI; `#FACE15` only for hot badges |
| 04 | 飞书 Feishu / Lark | `references/china/feishu.md` | `#FFFFFF` + `#F5F6F7` + `#3370FF` blue | SaaS, docs, productivity, admin dashboards | 1px `#DEE0E3` hairlines, 3-level gray text, strict left alignment |
| 05 | 美团 Meituan | `references/china/meituan.md` | `#F7F8F9` + `#FFD100` yellow + `#111925` ink | Local services, food delivery, ordering flows | Dark `#111925` text on yellow buttons (never white text on yellow) |
| 06 | 哔哩哔哩 bilibili | `references/china/bilibili.md` | `#FFFFFF` + `#00AEEC` blue + `#FF6699` pink | Video platforms, creator communities, media hubs | Blue for all interactive controls; pink strictly for brand/VIP moments |
| 07 | 淘宝 Taobao | `references/china/taobao.md` | `#F5F5F5` + `#FF5000` orange + `#FFF1EB` tint | E-commerce, product cards, promo landing pages | Price is the visual anchor (`Inter V` digits); no borders on product cards |
| 08 | 知乎 Zhihu | `references/china/zhihu.md` | `#FFFFFF` / `#F8F8FA` + `#1772F6` blue | Q&A, blogs, long-form reading, knowledge bases | Typography first with generous line-height; `#8491A5` for all metadata |
| 09 | 网易云音乐 NetEase Music | `references/china/netease-music.md` | `#242424` dark header + `#F7F7F7` + `#C20C0C` red | Music players, playlists, dense list-based web apps | Dark top bar with light content area; red only marks "now playing" and progress |
| 10 | 支付宝 Alipay (AntD Mobile) | `references/china/alipay-antd-mobile.md` | `#F5F5F5` + `#1677FF` blue + `#FF3141` danger | Finance, billing, wallets, multi-entry utility hubs | 4-icon blue top grid, large monetary figures; red strictly for risk/errors |

### Part B: 14 Global Craft Apps (`references/foreign/`)

| # | Style | Reference File | Palette Signature | Best-Fit Products | Visual DNA |
| --- | --- | --- | --- | --- | --- |
| 11 | Linear | `references/foreign/linear.md` | `#08090A` void + `#15171C` + `#5E6AD2` indigo | Dev tools, issue trackers, dark SaaS | Hairline 1px, Weight 510, Dark Native |
| 12 | Stripe | `references/foreign/stripe.md` | `#F6F9FC` ice + `#0A2540` navy + `#635BFF` blurple | Payments, API docs, B2B fintech SaaS | Diagonal Mesh, API Craft, Crisp Elevation |
| 13 | Notion | `references/foreign/notion.md` | `#FFFFFF` + `#F7F6F3` cream + `#37352F` warm ink | Wikis, docs, notes, minimal workspaces | Blank Page, Ink + Paper, 4% Blue |
| 14 | Anthropic | `references/foreign/anthropic.md` | `#FAF9F5` cream + `#141413` + `#D97757` terracotta | AI assistants, research, editorial sites | Warm Paper, Editorial Serif, Bookish Calm |
| 15 | Mercury | `references/foreign/mercury.md` | `#171721` night + `#5266EB` indigo + `#EDEDF3` mist | Digital banking, fintech dashboards | Editorial Bank, Atmospheric Dark, Pill Actions |
| 16 | Ramp | `references/foreign/ramp.md` | `#FDFDFC` paper + `#1A1919` + `#E4F222` yellow | Corporate finance, ledgers, expense SaaS | Weight 400, 8% Yellow Rule, Two-Tone Type |
| 17 | PostHog | `references/foreign/posthog.md` | `#EEEFE9` linen + `#F7A501` gold + `#F54E00` orange | Dev analytics, open-source tools, indie apps | Anti-Corporate, OS Nostalgia, Tactile |
| 18 | Lovable | `references/foreign/lovable.md` | `#FCFBF8` paper + `#1C1C1C` + `#FF0178` / `#4B73FF` | AI builders, no-code platforms, creator tools | Warm Paper, Heart Spectrum, Creator Energy |
| 19 | Whop | `references/foreign/whop.md` | `#EAE8E3` stone + `#141414` + `#FA4616` vermilion | Digital marketplaces, creator commerce | Vermilion Accent, High Contrast, Zero Gradients |
| 20 | Granola | `references/foreign/granola.md` | `#F7F7F2` oat + `#292929` + `#B2C248` olive | AI meeting notes, journals, wellness apps | Gorpcore UI, Calm Notepad, Warm Human |
| 21 | Grok Build | `references/foreign/grok-build.md` | `#11100C` espresso + `#1F1C15` + `#F5F3EE` bone | AI IDEs, TUI/CLI tools, crafted dev products | Warm Dark, Oklab Borders, 3-Font System |
| 22 | Wispr Flow | `references/foreign/wispr-flow.md` | `#FCFBF5` ivory + `#FAF6D9` cream + `#E7E1FA` lilac | Voice AI, dictation, creative notebooks | Machine + Muse, Voice Rhythm, Fluid |
| 23 | Clay | `references/foreign/clay.md` | `#FFFAF0` cream + `#1A3A3A` teal + `#FF4D8B` pink | Data enrichment, GTM workflows, playful SaaS | Craft + Data, Tactile 3D, Color Blocks |
| 24 | HQ | `references/foreign/hq.md` | `#0B0B0E` obsidian + `#4F46E5` / `#A855F7` / `#F472B6` | Cloud infra, CLI platforms, AI infra | Infra Minimal, Spectrum Mark, CLI Native |

## Workflow

### Step 1: Identify or Recommend the Style

1. If the user already named one of the 24 apps (e.g., "用飞书风格做个后台" or "style it like Linear"), jump straight to Step 2.
2. If the user described a project without choosing a style, evaluate the product type, target audience (Chinese domestic vs. global), light/dark preference, and content density against the matrix above.
3. Recommend the top 2 matching styles (e.g., 1 Chinese + 1 Global when helpful, or top 2 in their preferred region) with a 1-sentence reason for each, and ask the user to confirm before generating files.
4. If the user asks to browse options, group by use case (SaaS/Dev, AI/Writing, Finance/Payment, Content/Social, Commerce/Local) so they can pick quickly.

### Step 2: Load the Full Reference Spec

Read the selected style's file from `references/china/<style>.md` or `references/foreign/<style>.md` before writing any design doc or code. Never guess hex values, font weights, or border radii from memory.

### Step 3: Deliver Project-Ready Style Outputs

Once the style is confirmed, generate what the user needs:

- **Default output (`DESIGN.md`)**: Create or output a complete `DESIGN.md` tailored to the user's project name and screens, preserving every exact hex token, typography scale, radius scale, spacing rhythm, Do rule, and Don't guardrail from the reference file.
- **Code tokens (when building UI or requested)**: Also generate CSS custom properties (`:root` variables) or Tailwind v4 `@theme` tokens matching the project's stack.
- **Direct UI implementation (when building pages/components)**: Apply the tokens and layout rules immediately, then verify the output against the style's Do and Don't checklist.

### Step 4: Self-Check Before Finishing

Verify the generated `DESIGN.md` or UI code against these anti-AI-taste guardrails:

- Primary brand color is restricted to its documented ratio and role (e.g., Ramp's 8% yellow rule, Notion's 4% blue, WeChat's single primary green button).
- Text contrast follows the exact foreground hierarchy (especially dark text on yellow/olive buttons for Meituan `#111925`, Ramp `#1A1919`, and Granola `#292929`).
- Border radius strictly matches the spec's scale (do not inflate small-radius systems like Zhihu `3-4px`, NetEase `2-4px`, or Linear `4/7/12px` into bubbly cards).
- Shadows and gradients are omitted where the spec forbids them (WeChat WeUI, Xiaohongshu, Whop).

## Gotchas

- **Do not mix multiple styles by default**: Pick one cohesive design system per project; only customize the brand accent if the user explicitly asks to rebrand.
- **Always include restraint rules in `DESIGN.md`**: Hex codes alone are not enough. Include the "Don't / 避坑" rules so downstream coding agents know where NOT to use accent colors or gradients.
- **Respect desktop vs. mobile adaptation**: Keep exact color, radius, and restraint tokens while adapting column counts and max-width containers to the target viewport.
