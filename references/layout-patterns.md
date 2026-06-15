# MenuPilot 布局模式

## Master-Detail 工作台（默认导入后布局）

```
┌─ TopBar (sticky, bg-white/85 backdrop-blur) ────────────────┐
│ Logo · MenuPilot    │  "A calibrated digital twin..."       │
├─ Stepper ──────────────────────────────────────────────────┤
│  [1 导入] [2 Persona] [3 校准] [4 模拟] [5 建议] ...       │
├──────────────┬──────────────────────────────────────────────┤
│ 左栏 280px   │ 右内容区 (min-w-0)                            │
│ sticky top-24│                                               │
│              │  ● 步骤标题 (紫色序号圆 + H2 + 引导语)         │
│  ● 菜单导入  │  <Scene /> (key={step} → mp-scene-enter)      │
│  │ (连线)    │                                               │
│  ✓ Persona  │  ┌─ sticky bottom bar (ContinueCue) ────────┐ │
│  │          │  │ 本段完成 · 拟合99.0%  [下一步·并行模拟→] │ │
│  ● 校准     │  └──────────────────────────────────────────┘ │
│  ...        │                                               │
└──────────────┴──────────────────────────────────────────────┘
```

```tsx
<main className="max-w-[1320px] mx-auto px-6 py-8 w-full
                grid lg:grid-cols-[280px_1fr] gap-8 items-start">
  <aside className="lg:sticky lg:top-24">
    <StepSidebar ... />
  </aside>
  <section className="min-w-0">
    {/* 步骤标题行 */}
    <div className="flex items-start gap-3 mb-6">
      <span className="tnum w-8 h-8 rounded-full flex items-center justify-center
                       text-sm font-bold"
            style={{ background: "#eee7fa", color: "#592bce" }}>{step}</span>
      <div>
        <h2 className="text-2xl font-bold" style={{ color: "#312974" }}>{title}</h2>
        <p className="text-sm text-neutral-500 mt-1">{lead}</p>
      </div>
    </div>
    {/* 场景内容：key={step} 触发 mp-scene-enter 重播 */}
    <div key={step} className="mp-scene-enter"><Scene /></div>
    {/* Sticky 底部行动条 */}
    {showContinue && (
      <div className="mp-fade-up sticky bottom-0 z-20 mt-8">
        <div className="flex items-center justify-between py-3 px-4 -mx-4
                        border-t border-neutral-100"
             style={{ background: "rgba(255,255,255,0.92)", backdropFilter: "blur(8px)" }}>
          <span className="text-xs text-neutral-400">本段完成 · {summary}</span>
          <button className="mp-btn-primary ...">下一步 · {nextTitle} →</button>
        </div>
      </div>
    )}
  </section>
</main>
```

## EntryHero 进场态

导入前不展示工作区——只给品牌 + 大 CTA + 产品预览。

```tsx
// 全屏居中布局
<div className="min-h-[calc(100vh-64px)] flex flex-col items-center
                px-6 pt-[8vh] pb-16 text-center">
  {/* 背景渐变 wash — pointer-events-none，不挡交互 */}
  <div className="fixed inset-0 pointer-events-none" style={{
    background: "radial-gradient(60% 50% at 50% 30%, #ede6ff 0%, transparent 70%),
                 radial-gradient(50% 40% at 80% 60%, #f0e9f7 0%, transparent 60%)"
  }} />
  {/* H1: font-display, clamp(40px, 5.2vw, 80px), 0.98, -0.04em, 600 */}
  {/* 副文案: text-xl, neutral-500, max-w-2xl */}
  {/* CTA: PrimaryButton, px-8 py-3.5, text-base */}
  {/* 产品预览图: max-w-5xl mx-auto mt-12, 悬浮卡片 + 渐变底色 */}
</div>
```

**轮换词融入**：H1 内 `<RotatingWord />`（见 `component-patterns.md` §5），
`inline-grid` 同格堆叠 + clip-path 窗口，零 CLS。

## MenuCanvas 3×3 网格

用于按真实物理位置渲染对象（菜单、货架、平面图等）。必须严格按 zone 落 3×3
（不是按类别/列表），使"图"与"位置数据"逐格一致。

```tsx
const ROWS = ["top", "mid", "bottom"] as const;
const COLS = ["left", "center", "right"] as const;

// 按 page 过滤 → 3×3 grid
<div className="menu-paper">
  {/* 店名页眉：font-serif, 衬线 */}
  <div className="text-center border-b border-dashed"
       style={{ borderColor: "rgba(184,134,11,0.5)" }}>
    金龙阁 Golden Dragon · 第 {page} 页 PAGE {page}
  </div>
  {/* 3×3 网格 */}
  <div className="grid grid-cols-3">
    {ROWS.map(row => COLS.map(col => {
      const zone = `${row}-${col}`;
      const dishes = items.filter(i => i.position.zone === zone).sort(inCellOrder);
      return (
        <div key={zone} className="relative" style={{ minHeight: 74 }}>
          {/* showZoneGrid: 淡金虚线格线 + 角上zone名 */}
          {showZoneGrid && <ZoneOverlay zone={zone} golden={golden} />}
          {/* 每道菜一个 DishCard */}
          {dishes.map(dish => <DishCard key={dish.id} ... />)}
        </div>
      );
    }))}
  </div>
</div>
```

### 双视觉域原则

- **产品 chrome**（导航、按钮、卡片、图表）：sans-serif，ConnexUp token
- **菜单画布**（被分析的对象）：serif，暖纸底色，金色虚线
- **分析标注层**（九宫格 zone 框、盲区高亮、黄金三角框选）：回到产品 token —— 标注属于工具，不属于菜单

### 三态视觉（叠加在 DishCard 上）

| 状态 | 视觉 | 用途 |
|------|------|------|
| golden | 淡紫底 `rgba(89,43,206,0.06)` | 当前活跃高可见区 |
| moved | 紫实线框 + 淡紫底 + mp-box-pop | 挪位操作的 hero moment |
| missed (高代价) | 红实底框 + `rgba(219,55,31,0.15)` 底 + 角标 | base_p ≥ 0.7 |
| missed (低代价) | 红虚线描边 `rgba(219,55,31,0.55)` | base_p < 0.7 |

### showZoneGrid 开关

- `false`（默认）：干净拟真菜单——答辩/demo 的主体视觉
- `true`：叠淡金 3×3 参考线 + 每格角上中文 zone 名 + golden 格淡紫底——教学辅助

三态分工保留且**故意不统一**：
- 导入页 = false（干净的拟真菜单）
- 模拟页 = true（叠网格讲盲区）
- 对比页 = false（干净前后对照，突出 moved hero moment）
