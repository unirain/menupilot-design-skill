# MenuPilot 动效系统

所有动效均为确定性 CSS `@keyframes`，不使用 framer-motion 等第三方库（断网安全）。

## 运动 Token

```css
/* 缓动曲线 */
--ease-standard: cubic-bezier(0.4, 0, 0.2, 1);    /* Material standard — 按钮/UI过渡 */
--ease-out:      cubic-bezier(0, 0, 0.2, 1);        /* decelerate — 元素入场 */
--ease-owner:    cubic-bezier(0.215, 0.61, 0.355, 1); /* owner.com — 阶段展开 */

/* 时长阶梯 */
--dur-micro:   150ms;  /* 按钮press 触觉反馈 */
--dur-base:   300ms;   /* 默认过渡 */
--dur-enter:  420ms;   /* 分镜/scene入场 */
--dur-stage:  560ms;   /* 竖流向阶段展开（叙事感） */
```

## 关键帧动画

### mp-fade-up（最常用 — 通用元素入场）
```css
@keyframes mp-fade-up {
  from { opacity: 0; transform: translateY(16px); }
  to   { opacity: 1; transform: translateY(0); }
}
.mp-fade-up { animation: mp-fade-up 480ms var(--ease-out) both; }
```

### mp-scene-enter（分镜切换 — React key={step} 触发重播）
```css
@keyframes mp-scene-enter {
  from { opacity: 0; transform: translateY(10px); }
  to   { opacity: 1; transform: translateY(0); }
}
.mp-scene-enter { animation: mp-scene-enter var(--dur-enter) var(--ease-out) both; }
```
用法：`<div key={step} className="mp-scene-enter"><Scene /></div>`

### mp-stage-enter（两段式揭幕第二阶段）
```css
@keyframes mp-stage-enter {
  from { opacity: 0; transform: translateY(28px); }
  to   { opacity: 1; transform: translateY(0); }
}
.mp-stage-enter { animation: mp-stage-enter var(--dur-stage) var(--ease-owner) both; }
```

### mp-flip-in（卡片翻转入场 — Persona卡片）
```css
@keyframes mp-flip-in {
  from { opacity: 0; transform: perspective(800px) rotateY(-35deg); }
  to   { opacity: 1; transform: perspective(800px) rotateY(0); }
}
.mp-flip-in { animation: mp-flip-in 560ms var(--ease-out) both; }
/* 卡片用 animation-delay 交错：第2张 delay 160ms，第3张 delay 320ms */
```

### mp-box-pop（建议/挪位标记弹出）
```css
@keyframes mp-box-pop {
  from { opacity: 0; transform: scale(0.9); }
  to   { opacity: 1; transform: scale(1); }
}
.mp-box-pop { animation: mp-box-pop 360ms var(--ease-standard) both; }
```

### mp-ocr-sweep（OCR 扫描线剧场 — 唯一超过600ms的）
```css
@keyframes mp-ocr-sweep {
  from { top: 0%; }
  to   { top: 100%; }
}
.mp-ocr-sweep { animation: mp-ocr-sweep 1200ms ease-out; }
```

### mp-float / mp-float-slow（Hero 悬浮卡片）
```css
@keyframes mp-float {
  0%, 100% { transform: translateY(0); }
  50%      { transform: translateY(-8px); }
}
.mp-float      { animation: mp-float 6s ease-in-out infinite; }
.mp-float-slow { animation: mp-float 8s ease-in-out infinite; }
```

### mp-rotate（Hero 轮换词 — 零 CLS）
```css
.mp-rotate {
  display: inline-grid;
  grid-template-columns: 100%;  /* 单列，宽度随当前词测量 */
  justify-items: center;
  clip-path: inset(-0.04em 0);
  transition: width 480ms cubic-bezier(0.76, 0, 0.24, 1);
}
.mp-rotate-word {
  grid-area: 1 / 1;             /* 同格堆叠 */
  opacity: 0;
  transform: translateY(120%);
}
.mp-rotate-word.is-active  { opacity: 1; transform: translateY(0); }
.mp-rotate-word.is-leaving  { opacity: 0; transform: translateY(-120%); }
/* transitions: transform 480ms + opacity 480ms，cubic-bezier(0.76,0,0.24,1) */
/* JS 计时器每 2.4s 换一个词；measure offsetWidth → setState(slotW) 防抖动 */
```

## 按钮交互语法（ConnexUp darken ladder）

```css
.mp-btn-primary {
  background: var(--color-secondary-600);  /* #592bce */
  transition: background-color var(--transition-base),
              transform var(--dur-micro) var(--ease-standard),
              box-shadow var(--transition-base);
}
.mp-btn-primary:hover:not(:disabled) {
  background: var(--color-secondary-700);  /* #4822c5 — DARKEN */
  box-shadow: 0 4px 16px rgba(89,43,206,0.3);
}
.mp-btn-primary:active:not(:disabled) {
  background: var(--color-secondary-900);  /* #090bb4 — darkest */
  transform: translateY(1px);              /* press dip */
  box-shadow: none;
}
.mp-btn-primary:disabled { opacity: 0.45; cursor: not-allowed; }
```

## prefers-reduced-motion（必须）

```css
@media (prefers-reduced-motion: reduce) {
  .mp-fade-up, .mp-flip-in, .mp-box-pop, .mp-ocr-sweep,
  .mp-pulse, .mp-scene-enter, .mp-stage-enter, .mp-chrome-in,
  .mp-float, .mp-float-slow, .mp-gauge-arc { animation: none !important; }
  .mp-rotate, .mp-rotate-word { transition: none !important; }
  .mp-btn-primary, .mp-btn-secondary, .mp-btn-ghost,
  .mp-interactive { transition: none !important; }
  .mp-interactive:hover { transform: none !important; }
  .mp-summary { transition: none !important; }
}
```

## 动效铁律

1. **≤600ms** — 除 OCR 扫描线（1200ms，叙事剧场）和 hero 悬浮（6-8s，装饰）外，所有动效不超 600ms
2. **CSS 动画，不用 JS setTimeout** — 用 `animation-delay` + `animation-fill-mode: both` 控制时间轴
3. **React key 改变触发重播** — 场景切换 = key={step} → 卸载重挂 → CSS animation 自动重播
4. **prefers-reduced-motion 全部停掉** — 不是"缩短"，是 `animation: none`
