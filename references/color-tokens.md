# MenuPilot 色彩 Token 完整参考

以下色值直接从 ConnexUp 官网生产 CSS 提取（非目测近似值），并冻结为 MenuPilot 的
视觉 token。亮色基底是硬约束——不做暗色主题。

## CSS 自定义属性（`globals.css` `@theme` 块）

```css
/* Primary — 深靛蓝（标题、导航、重文本） */
--color-primary-900: #312974;
--color-primary-700: #444497;
--color-primary-500: #5356ad;
--color-primary-300: #848bc5;
--color-primary-100: #c9cce7;
--color-primary-50:  #eaebf5;

/* Secondary — 品牌紫（主 CTA、强调、链接、选中态）⭐ 主品牌色 */
--color-secondary-900: #090bb4;  /* active 最深 */
--color-secondary-700: #4822c5;  /* hover 暗化 */
--color-secondary-600: #592bce;  /* ← 主 CTA 色，唯一强调色 */
--color-secondary-400: #7f51db;  /* 分布柱、次级紫 */
--color-secondary-200: #b59be9;  /* 完成态连线 */
--color-secondary-50:  #eee7fa;  /* 浅底、选中背景 */

/* Neutral — 灰阶（正文、边框、底色） */
--color-neutral-900: #111827;
--color-neutral-700: #374151;
--color-neutral-500: #6b7280;
--color-neutral-400: #9ca3af;
--color-neutral-300: #d1d5db;
--color-neutral-100: #f3f4f6;
--color-neutral-50:  #f9fafb;  /* body 背景 */

/* 功能色 */
--color-danger:  #db371f;   /* 盲区/风险/删除 */
--color-success: #16a34a;   /* 通过/解锁/完成勾 */
--color-logo:    #ae7bff;   /* 浅紫点缀，仅 logo */
```

## Persona 三色（与品牌紫解耦）

```ts
// lib/colors.ts — persona 身份色 ≠ 品牌色 ≠ 语义色
p1: "#0E7490"  // 靛青 — 价格敏感型
p2: "#B45309"  // 琥珀 — 高价值型
p3: "#15803D"  // 绿   — 健康家庭型
```

**关键约束:** 同一 persona 在卡片、轨迹流、满意度对比中全程用同一颜色——观众靠颜色追角色。
不用紫色代表 persona（否则和品牌紫混淆）。

## 轨迹 Action 色

```ts
attracted: "#7f51db"  // secondary-400
hesitated: "#848bc5"  // primary-300
skipped:    "#9ca3af"  // neutral-400
ordered:    "#374151"  // 中性深灰（绿只留给正向变化）
```

## 评估状态徽标色

```ts
good: { bg: "#592bce", color: "#fff" }              // 品牌紫实心
warn: { bg: "#fff", color: "#6b7280", border: "#d1d5db" }  // 白底灰描边
risk: { bg: "#fee2e2", color: "#db371f" }           // 红底红字
```

## 品牌渐变（仅 hero/装饰，不用于按钮）

```css
--gradient-hero:   linear-gradient(131deg, #ede6ff 0%, #f0e9f7 47%, #fffff9 97%);
--gradient-card:   linear-gradient(180deg, #ffedfe 8%, #e0b7f5 92%);
```

## 菜单纸面（MenuCanvas 拟真域）

```css
/* 纸张底色 */
background: radial-gradient(circle at 20% 0%, #fbf6ea 0%, transparent 55%),
            linear-gradient(180deg, #fdf9f0 0%, #f7efdd 100%);
/* 纸张前景/菜名/价格 */
color: #3a2a15;
.menu-dish-name { color: #7a1f17; }  /* 深红衬线 */
/* 纸张边框与阴影 */
border: 1px solid #e4d4ab;
box-shadow: 0 6px 30px rgba(120,80,20,0.14);
/* 金色虚线网格（showZoneGrid=true） */
stroke: rgba(184,134,11,0.4);
/* 英文名/副文本 */
color: #9a7b2e;  /* 金色系 */
/* 招牌/高毛利金标 */
color: #b8860b;
```

## 使用规则

1. **单紫色系贯穿** — 产品只用一个强调色 `#592bce`，不做多色主题
2. **按钮 hover 暗化、不增亮** — `secondary-600` → hover `secondary-700` → active `secondary-900`
3. **语义色不重叠** — success 绿 ≠ persona 绿 ≠ 菜单绿，亮度/场景不同，不撞
4. **灰色只做衬底** — 正文用 primary-900/neutral-700，灰色（neutral-400/500）只用于次级文字和边框
