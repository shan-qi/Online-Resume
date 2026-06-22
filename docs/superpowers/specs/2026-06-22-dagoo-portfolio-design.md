# DQ / Dagoo 个人官网 — 设计文档

> 日期：2026-06-22 ｜ 交付：单页静态 `index.html`（零依赖，自包含）

## 0. 目标

一个精美的个人 + 工作室官网，展示 DQ（单琦）以独立开发者身份在 **Dagoo** 旗下做的
App，让访客一眼知道「我做了哪些 App」。首发收录 **ShotCapsule**（已上架，海外 App
Store），结构上为后续新增 App 留好位置。

## 1. 身份与内容

| 项 | 值 |
|---|---|
| 昵称（Hero 主标题） | **DQ** |
| 真名 | 单琦 · Qi Shan |
| 角色 | 独立开发者 / Indie iOS Developer |
| 工作室品牌 | Dagoo — *Small, focused apps for your iPhone* |
| 联系邮箱 | xq3720@gmail.com |

**Hero 标语（最终 · Dagoo 工作室理念宣言风）**
- 中文：不堆功能，只解决一个真问题。把小事做到精致，是 Dagoo 的全部。
- EN：No feature bloat — just one real problem, solved well. Doing small things beautifully is all Dagoo is about.

## 2. 视觉方向 A — 清新极简（Apple 风）

- **色板**（沿用现有 Dagoo 品牌）：翡翠绿 `#1E9E5B`（主点缀）、薄荷 `#E8F6EE`（浅底）、
  近黑 `#14211B`（正文）、`#566860`（次要文字）、`#9AA8A0`（弱化）、纯白卡片。
- **字体**：系统字体栈（`-apple-system / SF / 苹方 / Segoe UI`），大标题重字重、宽松行高。
- **质感**：大量留白；柔和阴影 `0 4px 14px rgba(22,36,30,.06)`；圆角 18–24px 卡片；
  顶部一抹绿色径向渐变光晕做 Hero 背景；轻微毛玻璃。
- **动效**：克制——滚动淡入、按钮/卡片 hover 微抬升，`prefers-reduced-motion` 时关闭。
- 响应式：移动优先，桌面居中容器（max-width ~1080px）。

## 3. 页面结构（单页）

1. **顶栏** — 左 `Dagoo` 字标；右 导航（作品 / 关于 / 联系）+ **中 / EN 语言切换**。
2. **Hero** — `DQ` 大标题 + 「单琦 · Qi Shan · 独立开发者」+ 一句话定位 + 绿色光晕背景。
3. **作品 Works** — ShotCapsule 主卡片（见 §4）。栅格为后续 App 预留扩展。
4. **关于 About** — Dagoo 理念 + 隐私优先一段话。
5. **联系 / Footer** — 邮箱、语言切换、版权 `© 2026 Dagoo`。

## 4. ShotCapsule 卡片数据

- **图标**：复制 `AppIcon-1024.png` 到 `官网/assets/shotcapsule-icon.png`，站点自包含。
- **标语**：中「读懂每张截图，几分钟了结你的截图收件箱。」/ EN「Keep your screenshots
  in check — clean them in minutes.」
- **徽章**：醒目「**已上架 · 海外 App Store**」/「Live · International App Store」——
  绿底圆角，避免国区用户误点。
- **特性三点**：① 过期检测 ② 内容动作（读懂内容给动作）③ 全程本地、隐私优先。
- **下载按钮**：链接用占位常量 `SHOTCAPSULE_APPSTORE_URL`（页面顶部 JS 单点定义），
  地址到手后一行替换；地址为空时按钮置灰提示「即将提供」。
- 旁配一个纯 CSS 手机模型示意（复用品牌色，不依赖真实截图）。

## 5. 双语机制

- 文本节点用 `data-zh` / `data-en` 双属性；顶部切换按钮切 `lang` 并更新 `<html lang>`。
- 默认中文；选择写入 `localStorage`，下次记住。
- 纯前端、无构建步骤。

## 6. 交付物与约束

- 单个 `index.html`（内联 CSS + 少量 JS）+ `assets/shotcapsule-icon.png`，置于 `官网/`。
- 零依赖、零构建，和现有隐私页技术栈一致，可直接静态托管。

## 7. 不做（YAGNI）

- ❌ 空瓶记（暂不收录，上线后再加）
- ❌ 博客 / CMS / 框架（Astro/Next）
- ❌ 深色模式、后台、分析埋点

## 8. 待办

- ⏳ ShotCapsule 海外 App Store 链接（用户稍后提供，先用占位常量）。
