# 用 MenuPilot Token 制作幻灯片

本指南说明如何用 menupilot-design 的视觉 token 制作 HTML 幻灯片（deck）。
幻灯片外壳与导出脚本冻自 huashu-design 的生产管线，可直接使用。

---

## 架构选型

默认走 **HTML 单文件**——所有 `<section>` 堆在同一文件里 + `<deck-stage>` 外壳。
一页一个 `<section class="slide" data-i="N">`，精确 1920×1080。

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head><meta charset="UTF-8"><title>Deck Title</title></head>
<body>
<deck-stage>
  <section class="slide" data-i="1"><!-- 封面 --></section>
  <section class="slide" data-i="2"><!-- 痛点 --></section>
  <!-- ... -->
</deck-stage>
</body>
</html>
```

`<deck-stage>` 是 Web Component（`assets/deck_stage.js`），提供：
- auto-scale 自适应窗口（`fit()` 缩放，任意分辨率投屏不溢出）
- 键盘导航（←/→/Space/Home/End/Esc）
- slide counter（当前/总数）
- 打印 PDF（Cmd+P 一页一 slide）
- localStorage 持久化当前 slide

**✅ 这是永远默认的基础产物。** PDF/PPTX 都是从这个 HTML 一行命令导出的快照。

---

## 样式加载 minimal template

```html
<style>
  /* 1. 菜单字体 — menu-pilot 的品牌 token */
  @font-face {
    font-family: "Inter";
    src: url("./fonts/inter-latin-var.woff2") format("woff2");
    font-weight: 100 900; font-display: swap;
  }
  /* 2. 菜单字体 — 品牌 token（从 menupilot-design/color-tokens.md 取） */
  :root {
    --accent: #592bce;
    --accent-700: #4822c5;
    --dark: #312974;
    --ink: #111827;
    --ink-2: #374151;
    --mute: #6b7280;
    --mute-2: #9ca3af;
    --hair: #e5e7eb;
    --sunk: #f3f4f6;
    --card: #ffffff;
    --accent-soft: rgba(89,43,206,.12);
    --danger: #db371f;
    --success: #16a34a;
    --gradient-hero: linear-gradient(131deg, #ede6ff 0%, #f0e9f7 47%, #fffff9 97%);
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { background: #000; }
  section.slide {
    width: 1920px; height: 1080px;
    background: #fff;     /* ⚡️ 亮底是硬约束 */
    position: relative; overflow: hidden;
    font-family: Inter, "HarmonyOS Sans SC", "PingFang SC", sans-serif;
  }
  section.slide.active { display: block; }
  .hl { color: var(--accent); }  /* 强调文字 */
  .tnum { font-variant-numeric: tabular-nums; font-feature-settings: "tnum"; }
</style>
```

---

## 单页排版约束

| 约束 | 要求 |
|------|------|
| 页标题 | **H1，64–80px，bold**，颜色 `--dark` |
| 大字陈述 | 56px |
| 正文要点 | **≥32px**，每页 ≤5 条、每条 ≤2 行 |
| 图表轴标签/注释 | ≥24px |
| 引用/出处小字 | ≥20px（下限，再小投影糊） |
| slide counter | `kicker-r` 固定在右下角，21px，`--mute-2`，uppercase，不抢视觉 |
| 页码 | **不要在单页内画页码**——由 `<deck-stage>` 计数器承载 |

**幻灯片铁律**:投影 3 米外可读。正文 ≥32px、任何文字 ≥20px。文字色最浅 `--mute`（`6b7280`）。

---

## 页面模式速查

```
模式 A · 痛点页 (hero)
├─ 左栏：大标题 (H1 64-80px) + 要点列表 (≥32px)
├─ 右栏：拟真图片/截图（框装 + 轻投影）
└─ 底角：署名 + kicker-r

模式 B · 流程图页
├─ eyebrow 页眉 (左上，细字 + 品牌紫 dot)
├─ H1 标题
└─ 横向管线（节点用紫色胶囊，箭头 primary-300）

模式 C · 对照表页
├─ 表头 primary-900 白字
└─ 每行：技术名 (520px) + 为什么 (1fr)，斑马纹 neutral-50

模式 D · 封面 / 谢谢页
├─ 全页 hero-gradient 淡紫底
├─ eyebrow + 大标题 + 副文
└─ 署名 + kicker

模式 E · 技术附录 (备 Q&A)
├─ 2×2 公式卡网格
└─ 底部交叉验证带 (sunk 底 + accent 竖条)
```

---

## 字体本地打包

**MUST：字体文件 woff2 进仓库**，不引 Google Fonts / CDN——断网可放。

从 menupilot-design 项目复制：
```
fonts/inter-latin-var.woff2
fonts/instrument-sans-latin-var.woff2
fonts/hsc-regular-subset.woff2
fonts/hsc-bold-subset.woff2
```

---

## 内置资源本地化

所有图片/截图/logo **base64 内联**或本地路径，禁止运行时网络请求。
build 脚本负责把外部引用替换为 base64 内联（见 `scripts/`）。

---

## 导出 PDF

```bash
# 单文件 deck-stage 版本 → 逐页高清截图 → PDF
node scripts/export_deck_pdf.mjs --file menupilot-deck.html --out menupilot-deck.pdf

# 多文件 slides/ 版本 → 按文件名排序导出
node scripts/export_deck_pdf.mjs --slides slides/ --out menupilot-deck.pdf
```

---

## 导出可编辑 PPTX（有代价）

⚠️ HTML→可编辑 PPTX 要求 HTML 从第一行就按 **4 条硬约束** 写：

1. 所有文字包在 `<p>`/`<h1>`-`<h6>` 里（禁止 div/span 直接放文字）
2. `<p>`/`<h*>` 自身不能有 background/border/shadow（放外层 div）
3. `<div>` 不能用 `background-image`（用 `<img>` 标签）
4. 不用 CSS gradient、web component、复杂 SVG 装饰

**menu-pilot deck 的实际路径**:视觉自由的 HTML（渐变、绝对定位、SVG 图表）几乎无法转可编辑 PPTX。
👉 **改为每页整图 PPTX**：Playwright 2× 渲染每页为 3840×2160 图片 → python-pptx 打包。

```bash
# 1. 高清渲染（Playwright，3840×2160）
node scripts/export_slides_hi.mjs
# 2. 打包成 PPTX（python-pptx）
python3 scripts/build_pptx.py
```

---

## 演示前检查清单

- [ ] 断网状态下字体、图片全部正常加载（零 CDN）
- [ ] 全屏（F）后任意页文字清晰可读（3 米外）
- [ ] PPT→live demo 切换时颜色/字体无跳变（token 一致）
- [ ] 投影尺寸自适应（deck-stage 的 scale-to-fit 正常工作）
- [ ] PDF 备份已导出
- [ ] 视频备用（如有）已内嵌或本地路径可访问
