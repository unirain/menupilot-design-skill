# MenuPilot 关键组件实现模式

以下是从生产代码中提取的可复用组件模式——不是复制粘贴，是理解其设计意图后在新项目中重现。

## 1. 单一下一步不变式（ContinueCue × StepFooter 协作）

这是全产品最精密的交互约束：同屏至多一个推进入口。

**共享判断 `cueVisible`**（store 单一函数，所有组件读同一来源）：
```ts
export function isCueVisible(state): boolean {
  switch (state.step) {
    case 1: return !!state.menu;
    case 2: return !!state.personas;
    case 3: return !!state.calibration && state.calibration.fit >= 0.85;
    case 4: return state.liveTrajectories.length >= 3;
    case 5: return !!state.suggestions;
    case 6: return !!state.appliedId && !state.applying && !!state.afterSummary;
    default: return false;  // step 7 终点
  }
}
```

**ContinueCue（结果区内的上下文入口）**：
```tsx
function ContinueCue() {
  const { step, goStep, cueVisible } = useDemo();
  if (!cueVisible || step >= 7) return null;
  const next = STEPS.find(s => s.n === step + 1);
  return (
    <div className="mp-fade-up flex justify-end mt-6">
      <button onClick={() => goStep(step + 1)} className="mp-btn-primary ...">
        下一步 · {next.title} →
      </button>
    </div>
  );
}
```

**StepFooter（底栏的全局入口）**：同一 cueVisible → 淡出让位。
```tsx
<button
  disabled={step === 7 || cedeToCue}
  style={{
    opacity: cedeToCue ? 0 : undefined,
    visibility: cedeToCue ? "hidden" : undefined,
    pointerEvents: cedeToCue ? "none" : undefined,
  }}
>
  下一步 →
</button>
```
不是卸载——占位防跳动。Fitts 友好：上一步/下一步成对放在右下角（实心主 + 幽灵次），不横跨整屏。

## 2. Stepper 门控（渐进披露）

```tsx
function Stepper() {
  const ready: Record<number, boolean> = {
    1: true,
    2: !!menu,
    3: !!personas,
    4: !!calibration && calibration.fit >= 0.85,  // 门禁！
    5: liveTrajectories.length >= 3,
    6: !!suggestions,
    7: !!suggestions,
  };
  // active: 品牌紫实底 + 紫色辉光 shadow
  // reachable: 白底 + 紫色序号圆 + 深灰文字, cursor pointer
  // locked: 灰底 + 灰序号, opacity 0.6, cursor not-allowed
}
```

## 3. GhostScaffold（空白态预告）

空房间不是一张白卡——底层铺 ghost 轮廓预告即将出现的内容。

```tsx
function GhostScaffold({ ghost, children }) {
  return (
    <div className="relative">
      {/* 底层骨架：纯装饰，aria-hidden + pointer-events-none */}
      <div aria-hidden className="pointer-events-none select-none">
        {ghost}
      </div>
      {/* 中央CTA：放射状白雾遮罩保证按钮对比度 */}
      <div className="absolute inset-0 z-10 flex items-center justify-center"
        style={{
          background: "radial-gradient(45% 60% at 50% 50%, rgba(255,255,255,0.95) 25%, rgba(255,255,255,0.6) 65%, transparent 100%)"
        }}>
        {children}  {/* 主CTA按钮 */}
      </div>
    </div>
  );
}
```

Ghost 骨架元素：
- `GhostCard` — 虚线边框卡片 `rounded-2xl border border-dashed border-neutral-200 p-5`
- `GhostBar` — 灰色圆角骨架条 `rounded-full bg-neutral-100`，`w` 用百分比模拟文字行长

## 4. StepSidebar（竖向步骤导航）

```tsx
// 圆形状态点 + 竖线连接的三态逻辑
const dotStyle = {
  active:  { bg: "#592bce", color: "#fff", shadow: "0 4px 14px rgba(89,43,206,0.35)" },
  done:    { bg: "#dcfce7", color: "#16a34a", text: "✓" },
  unlocked:{ bg: "#eee7fa", color: "#592bce", text: s.n },
  locked:  { bg: "#f3f4f6", color: "#c5c8d0", text: s.n },
};
// 连线：done 步之后 = #b59be9（紫），其余 = #e5e7eb（灰）
// 按钮背景：active = #f6f2fe（淡紫），其余 = transparent
// 摘要文案替换 sub：完成步显示 "拟合 99.0% · 已解锁" 代替原始副标题
```

## 5. 轮换词（Hero rotating-word）

```tsx
// 同格堆叠 + clip-path 窗口 + 零 CLS
// 所有词 grid-area: 1/1 重叠；inline-grid 容器宽度过渡到下个词实测宽
const [slotW, setSlotW] = useState<number>();
const measure = (idx) => {
  const el = wordRefs.current[idx];
  if (el) setSlotW(el.offsetWidth);
};
// 字体就绪后复量：document.fonts.ready.then(() => measure(idx))
// 窗口 resize 时复量：避免 clamp 字号下宽度漂移
// prefers-reduced-motion：不启动计时器，静止显示第一个词
// 间隔 2.4s；离开词 translateY(-120%) 淡出、进入词从 +120% 升入

<span className="mp-rotate" style={{ width: slotW }}>
  {words.map((w, i) => (
    <span
      ref={el => wordRefs.current[i] = el}
      className={`mp-rotate-word${i === active ? " is-active" : i === prev ? " is-leaving" : ""}`}
    >{w}</span>
  ))}
</span>
```

## 6. 确定性 vs AI 的视觉区分

```tsx
// 图例三色 — 产品可解释性的UI表达
<span className="chip llm">LLM：OCR / Persona / base_p</span>
<span className="chip code">确定性代码：校准 / 采样 / 位置物理</span>
<span className="chip data">数据：评价库 / 案例库</span>

// chip 颜色：
// LLM → 品牌紫 (#592bce)  — "AI评内容"
// code → 深色 (#312974)     — "代码管物理"
// data → 灰色 (#6b7280)     — "数据层"
```

## 7. MenuCanvas 三态视觉叠加

```tsx
// golden 格: 淡紫底色 (showZoneGrid 模式下)
background: "rgba(89,43,206,0.06)"

// moved 菜: 紫实线框 + 淡紫底 + 弹出动画
background: "rgba(89,43,206,0.08)"
boxShadow: "inset 0 0 0 1.5px #592bce"
className: "mp-box-pop"

// missed 盲区: 按代价分级
// 高代价 base_p >= 0.7 → 红实底框 + 红底 + 角标"盲区 78%"
background: "rgba(219,55,31,0.15)"
boxShadow: "inset 0 0 0 1.5px #db371f"
// 低代价 base_p < 0.7 → 红虚线描边
outline: "1px dashed rgba(219,55,31,0.55)"
outlineOffset: "-1px"
```

## 8. 两段式揭幕（校准）

```
阶段1: AI预估 → 点击"运行AI预估" → predictedDist条形图出现 (mp-stage-enter)
阶段2: 导入销量 → 点击"导入历史销量" → 灰色真实销量条叠加 + ClimbCurve动画 + 解锁徽章
```
每个阶段完成后 `cueVisible` 判定变化 → ContinueCue 出现。
