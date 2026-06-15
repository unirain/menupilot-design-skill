---
name: menupilot-design
description: >
  MenuPilot 产品 UI/交互设计系统 — 构建 SaaS 向导型产品界面的完整设计语言。
  触发场景：用户构建多步向导(wizard)、数据分析仪表板、AI 工具产品界面、
  master-detail 工作台、渐进披露(progressive disclosure)流程、带"校准/验证闭环"
  的 B2B 工具；或任何需要"日光精密仪器"美学（亮底、克制品牌紫、衬线数据质感、
  确定性动效语法）的产品原型。只要涉及上述模式之一就触发，即使没提 MenuPilot 这个词。
tags: [design-system, saas, wizard, progressive-disclosure, dashboard, product-ui]
---

# MenuPilot 产品设计系统

你不是做网页。你在构建一台**日光精密仪器**——亮底、可复现、每处交互携带意图、每段动效服务叙事。

本设计系统提取自 MenuPilot（AI 菜单增长模拟器）前端生产代码,是可复用的**设计 DNA**,
不绑定具体业务数据。它给你设计**决策原则**,不是填模板。

---

## 核心哲学

### 1. 日光精密仪器美学（不是"科技感"）

产品基底是**亮底**（#f9fafb neutral-50）,像实验室里的精密量具——干净、可读、
不靠暗色制造廉价科技感。唯一强调色是**产品紫 #592bce**,起视觉锚与 CTA 作用。
不用紫渐变,品牌紫只出现在:主按钮、链接、active 态、校准环 logo、selected/current 标记。

**亮色是硬约束**——不做暗色模式,不做暗底霓虹 glow。白底≠无聊，靠纵深阴影和
层次间距造"仪器感"而非靠暗色偷懒。

### 2. 渐进披露 = 产品骨架

不是一次性 dump 所有信息。每个步骤完成后才**解锁下一步**（门禁式 gating）:
- 步骤栏左侧竖向排列,圆形状态点 + 连接线（已完成打勾、当前段品牌紫高亮、
  未解锁灰底不可点）
- 同一屏只有**一个**推进入口（single next-step invariant）——要么本段完成后的
  ContinueCue（贴在结果区下方）,要么底部 sticky bar。两处共享同一个 `cueVisible` 判断,
  绝不同时出现两个"下一步"
- 进场态（空状态）= 品牌 hero + 一个大 CTA,不是空房间——用 ghost 骨架预告即将出现
  的内容,CTA 放在骨架中央

### 3. AI 评内容,确定性代码管物理

LLM 只参与内容理解层;布局、计算、采样全是确定性代码（同输入必同输出、断网可跑）。
这对应到 UI 上:**AI 做的事标品牌紫色 chip,确定性代码标深色 chip,数据标灰色 chip**。
三色图例让评委/用户一眼分清哪些是 AI 说的、哪些是算的。每种计算都带**可解释性标签**
（如 `owner_input` 标注成本来源），不编造。

### 4. 两套视觉域并存

产品 UI 用 sans-serif（Inter / HarmonyOS Sans SC）,干净、对齐、高可读性。
但要展示"真实世界的东西"（如菜单纸面、模拟轨迹里的 restaurant context）时,
切换进**衬线域**:serif 字 + 暖纸底色（`menu-paper`）+ 金色虚线分隔线。
两套域不混用,让用户本能区分"产品界面"和"模拟对象"。

---

## 视觉设计 token

### 色彩

```css
/* 品牌色 — 单紫色系（不用渐变） */
--color-secondary-600: #592bce;  /* 主 CTA / active / 强调 */
--color-secondary-700: #4822c5;  /* hover darken */
--color-secondary-400: #7f51db;  /* 次级 */
--color-secondary-200: #b59be9;  /* 完成态连线 */
--color-secondary-50:  #eee7fa;  /* 浅底、选中背景 */

/* 深靛蓝 — 标题、正文主要色 */
--color-primary-900: #312974;     /* H1/H2 */
--color-primary-500: #5356ad;     /* 价格敏感型 persona */
--color-primary-300: #848bc5;     /* 犹豫态轨迹 */

/* 中性灰阶 — 亮底基准 */
--color-neutral-50:  #f9fafb;     /* body bg */
--color-neutral-100: #f3f4f6;     /* 卡片底、hover wash */
--color-neutral-300: #d1d5db;     /* border */
--color-neutral-400: #9ca3af;     /* secondary text */
--color-neutral-500: #6b7280;     /* muted */
--color-neutral-700: #374151;     /* body text */
--color-neutral-900: #111827;     /* 最深（几乎不用,只用 primary-900） */

/* 语义色 — 与品牌紫解耦 */
--color-danger:  #db371f;         /* 盲区/风险/删除 */
--color-success: #16a34a;         /* 通过/解锁/完成勾 */
--color-p1: #0E7490;              /* persona 1 = 靛青（不是紫） */
--color-p2: #B45309;              /* persona 2 = 琥珀 */
--color-p3: #15803D;              /* persona 3 = 绿（不是紫） */
```

**关键规则:** persona 三色必须与品牌紫解耦——3 类客群各有独立身份色
（靛青/琥珀/绿）,拿紫代表 persona、又拿紫代表品牌 = 视觉混沌。
success 绿 ≠ persona 绿（亮度和场景不同,不撞）。

### 字体栈

```css
--font-sans: Inter, "HarmonyOS Sans SC", "PingFang SC", -apple-system, sans-serif;
--font-display: "Instrument Sans", Inter, "HarmonyOS Sans SC", ...;
--font-serif: "Songti SC", "STSong", "SimSun", Georgia, serif;
```

**使用规则:**
- 产品 UI (按钮/步骤栏/数据卡/表格)：`--font-sans`。正文 neutral-700,
  标题 primary-900,强调 secondary-600。
- 营销层 (hero H1/品牌字标)：`--font-display`。Instrument Sans 打头——
  极简 grotesque,气质对齐 Stripe/owner.com,仅 hero 使用,不侵入产品 UI。
- 菜单纸面 (真实世界对象模拟)：`--font-serif`。宋体/Georgia,"拟真质感"。

**字号刻度:** 产品 UI 收敛 6 档 (10/12/14/16/20/24px)。豁免:拟真菜单纸面的微缩
文字、hero 的 clamp 大字——这些是插画质感,不归入产品 UI 刻度。

**tabular-nums:** 所有数据数字（金额/%/步数/桌数）必须 `.tnum`——等宽数字不跳位。

### 间距与圆角

- 圆角:card 24px / inner 16px / chip 8px / pill 99px（全圆角按钮惯例）
- 卡片内边距: p-6 (24px)
- 章节间距: gap-8 (32px) 在网格间, mt-8 在竖流向节间
- 最大内容宽: 1280px (top bar) / 1320px (main content)

### 阴影

```css
--shadow-soft: 0 4px 24px rgba(49, 41, 116, 0.08);    /* 卡片悬浮基准 */
--shadow-lift: 0 6px 6px rgba(49,41,116,0.04),
               0 12px 28px rgba(49,41,116,0.12);       /* hover 浮起 */
--ring-focus: 0 0 0 3px rgba(89,43,206,0.28);         /* focus ring */
```

### 动效语法 (motion tokens)

**核心约束:所有动效 ≤600ms。** 产品工具不是微交互动画展——动效服务叙事和切换,
不炫技。

| Token | 值 | 用途 |
|-------|-----|------|
| `--ease-standard` | cubic-bezier(0.4, 0, 0.2, 1) | 按钮 hover/press, UI 组件过渡 |
| `--ease-out` | cubic-bezier(0, 0, 0.2, 1) | 元素入场 (fade+rise) |
| `--ease-owner` | cubic-bezier(0.215, 0.61, 0.355, 1) | 竖流向 progressive disclosure 阶段展开 |
| `--dur-micro: 150ms` | - | 按钮 press 触觉反馈 |
| `--dur-base: 300ms` | - | 默认过渡 |
| `--dur-enter: 420ms` | - | 分镜/scene 入场 |
| `--dur-stage: 560ms` | - | 竖流向阶段展开（最慢,叙事感） |

**按钮动效必须遵循 ConnexUp grammar:**
1. hover **DARKENS** 填充色（不是 brightness 增亮）——secondary-600→700→(active)900
2. active 下压 1px（`translateY(1px)`）
3. 全部在 `--ease-standard` 上、`--dur-base` 时长

**关键入场动画:**
- `mp-fade-up` (480ms): 通用元素入场,fade + translateY(16px→0)
- `mp-scene-enter` (420ms): **分镜切换**——这是最常用的。每切一步,
  右侧内容区 key={step} 触发重播
- `mp-stage-enter` (560ms): 竖流向大段展开（如校准两段式揭幕第二阶段）
- `mp-flip-in` (560ms): 卡片翻转入场（persona 卡）
- `mp-box-pop` (360ms): 建议/挪位标记弹出
- `mp-ocr-sweep` (1200ms): OCR 扫描线（唯一超过 600ms 的,因为它是叙事剧场）
- `mp-rotate` (480ms): hero 轮换词,inline-grid 同格堆叠 + clip-path,零 CLS

**prefers-reduced-motion 必须全部停掉**——所有 animation、transition 设为 none。

---

## 组件体系

### 架构分层

```
flow/
  EntryHero.tsx      ← 进场态（品牌+大CTA+产品预览图）
  Flow.tsx           ← 编排层：顶栏 + 左步骤栏(master) + 右内容区(detail)
  StepSidebar.tsx    ← 竖向步骤导航（状态点+连线—完成/选中/未解锁三态）
  HeroPreview.tsx    ← 进场态右侧产品预览图（纯装饰,CSS/SVG自绘）

Shell.tsx            ← 全局 chrome: TopBar(logo+状态badge), Stepper(横向步骤),
                       PrimaryButton, SecondaryButton, StepFooter(上一步/下一步),
                       ContinueCue(上下文"下一步"+阶段标题), LogoMark(校准环SVG)

atoms.tsx            ← 通用原子: Card, Pill, SceneHeader, EmptyPrompt,
                       GhostCard/GhostBar/GhostScaffold (空态骨架)

scenes/
  Scene1Import.tsx   ← 每个步骤 = 一个 scene 组件,自包含状态
  Scene2Personas.tsx
  Scene3Calibrate.tsx
  ...Scene7Compare.tsx

MenuCanvas.tsx       ← 3×3 九宫格渲染（双视觉域: menu-paper 衬线域）
evaluate/            ← AI 评估模式子流 (独立于主演示)
lib/
  store.tsx          ← React Context 全局状态(step/busy/cueVisible+数据)
  types.ts           ← 数据契约 mirror 后端
  colors.ts          ← 语义色常量(persona三色/action色/status徽标)
```

### 原子组件 API

不应在业务 scene 里裸写 `<button>` 或 `<div className="mp-card">`——
用原子组件保一致性:

- **Card**: `mp-card` 白卡容器。`<Card>children</Card>`
- **Pill**: 彩色小标签。`<Pill color="#0E7490" bg="#e0f2fe">价格敏感型</Pill>`
- **GhostScaffold**: 空态骨架——底层虚线 ghost 轮廓 + 中央 CTA 按钮（白雾遮罩保护对比度）
- **GhostCard**: 虚线边框卡片占位。`<GhostCard><GhostBar w="60%" /><GhostBar w="80%" /></GhostCard>`
- **GhostBar**: 灰色圆角骨架条,模拟将要出现的文字/图表
- **PrimaryButton**: 实心紫 pill 按钮。带 `loading` prop（spinner 替换文字）
- **SecondaryButton**: 白底紫边框 ghost 按钮
- ghost button: `mp-btn-ghost` class — 无边框透明,中性灰 hover wash
- **ContinueCue**: 上下文"下一步"入口,带下一阶段标题。只在 `cueVisible` 时渲染

### 按钮使用的铁律

**三态: hover darkens → active 下压 1px → disabled 降 opacity 0.45。**
所有的都遵循同一个 easing。不要给实心按钮做"hover 变亮"的 brightness bump——
那是 AI slop 的 signature。ConnexUp 的做法是:
1. `secondary-600` → hover `secondary-700` → active `secondary-900`(darken ladder)
2. 只有 hover 时给一层 `box-shadow: 0 4px 16px rgba(89,43,206,0.3)`（品牌紫辉光）
3. 所有 transition 在 `--dur-base` + `--ease-standard` 上

### StepFooter 和 ContinueCue 的协作

这是全产品最精巧的交互约束——单一下一步不变式:

```
StepFooter 底栏                    ContinueCue 内嵌
┌──────────────────────┐           ┌─────────────────────┐
│ 分镜 3/7             │           │ 结果区 (Persona卡...) │
│   上一步 | 下一步 →   │           │                     │
│   (当 cueVisible 时   │           │  [下一步 · 并行模拟 →]│ ← 上下文入口
│    淡出+inert)        │           │  (当 !cueVisible 时   │
└──────────────────────┘           │   不渲染)             │
                                   └─────────────────────┘
```

`cueVisible` 是两个组件共享的**单一判断**（store 里 `isCueVisible()`），
不可能漂移。StepFooter 在 cue 显示时并非卸载,而是 opacity→0 + visibility:hidden
+ pointer-events:none + inert——不出现但占位,避免底栏高度跳动。这是"设计系统的
整洁度"指标——两个渲染站点协调一个 UX 不变式,不能让它们各自判断。

### 步进器 (Stepper)

横向步骤条(顶栏下方),每个步骤 = 可点击按钮:
- **当前步**: 品牌紫实底 + 白色序号 + 紫色辉光 shadow
- **已完成/可到达**: 白底 + 紫色序号圆 + 深灰文字
- **未解锁**: 灰底 + 灰序号 + 不可点击 (opacity 0.6 / cursor not-allowed)

点击已解锁步骤 = 后门跳转（答辩时评委说"回到第 3 步"直接点）。

### 左栏步骤导航 (StepSidebar)

竖向,圆形状态点 + 竖线连接:
- 当前步: 紫圆 + 紫 glow + 右侧卡片紫淡底
- 已完成的: 绿圆 + 白勾（✓） + 连线转紫
- 可到达但未完成: 浅紫圆 + 紫数字 + 灰连线
- 未解锁: 灰圆 + 灰数字 + 不可点

完成段落**替换** sub 文案为该段的关键结果摘要:
"拟合 99.0% · 已解锁" 代替 "拟合真实销量"——给评委可扫读的证据链。

---

## 布局模式

### Master-Detail 工作台（默认）

```
┌─ TopBar (sticky, 白色毛玻璃 backdrop-blur) ──────────────┐
│ Logo · MenuPilot    │  "A calibrated digital twin..."    │
├─ Stepper (横向步骤条) ───────────────────────────────────┤
│  [1 菜单导入] [2 Persona] [3 校准] [4 模拟] [5 建议] ... │
├────────────┬─────────────────────────────────────────────┤
│ 左栏 280px │ 右内容区 (min-w-0)                          │
│ sticky     │  · 步骤标题 (紫色序号圆 + H2 + 引导语)       │
│ top-24     │  · Scene 组件 (key={step} → mp-scene-enter)  │
│            │  · sticky bottom bar (ContinueCue, 毛玻璃)   │
│  ● 菜单导入│                                             │
│  │ (连线)  │                                             │
│  ✓ Persona │                                             │
│  │         │                                             │
│  ● 校准    │                                             │
│  ...       │                                             │
└────────────┴─────────────────────────────────────────────┘
```

网格: `lg:grid-cols-[280px_1fr]`、gap-8、max-w-[1320px]、mx-auto。

### 进场态 (EntryHero) = 空状态

导入前不展示步骤栏——那是"空房间"。进场态:
1. 顶栏 (logo 居左,复用同一个 TopBar,切换零跳变)
2. 一句定位语（H1,`font-display`,clamp 大小,可含 rotating-word）
3. 一个大导入/开始按钮（品牌紫实心,`mp-btn-primary`）
4. 产品预览图/插画（自绘 CSS/SVG,不依赖外部图片 CDN）
5. 背景:淡紫 radial gradient wash（`pointer-events-none`,不挡交互）

**轮换词(Hero rotating-word):** `inline-grid` 同格堆叠 + `clip-path` 裁剪窗口 +
`grid-area: 1/1`。所有词在同格重叠（零 CLS）,离开词 translateY → -120% 淡出,
进入词从 +120% 升入归位。宽槽随当前词测量宽度过渡（`transition: width 480ms`）。
全部在 `cubic-bezier(0.76, 0, 0.24, 1)` 上。**prefers-reduced-motion 下完全静止**,
只显示第一个词、不启动计时器。槽宽用 JS 量 `offsetWidth` 再 `setState`(`slotW`),
字体就绪后(`document.fonts.ready`)复量避免 fallback 字体宽度漂移。

### 双模式并存

产品可同时支持两条用户路径:
- 模式 A: 演示/完整流程（带真实数据,可预演）
- 模式 B: 评估/快速诊断（无完整数据,给体检,挂"未经校准"disclaimer）

两模式共用一个 Shell（TopBar/Stepper 骨架）,但右侧内容区走不同 Flow 组件。
评估模式的所有 UI 结论必须带 **disclaimer 标签**（"免校准快检,完整能力在校准沙盒"）。

### 两段式揭幕 (Two-Stage Reveal)

当某一步有"导入外部数据解锁新信息"的语义时,不一次性展示:
- 第一阶段: AI 预估（走内部模型,挂"AI 预估"标签）
- 用户点击"导入数据"按钮 → 真数据注入
- 第二阶段: 校准结果覆盖（`mp-stage-enter` 剧场式展开,560ms decelerate）

### 3×3 网格画布 (MenuCanvas)

用于按**真实物理位置**渲染对象（菜单、货架、座位图等）。
与普通列表渲染不同——必须严格按 zone（行×列）落子:

- 3 行 (top/mid/bottom) × 3 列 (left/center/right)
- 同格多道竖向堆叠,按版面原始坐标稳定排序
- 正常模式: 干净拟真（`showZoneGrid=false`）——像真实纸面,无网格线
- 教学模式: 叠半透明金色虚线网格 + 每格角上标 zone 名 + golden 格淡紫底
  (`showZoneGrid=true`——答辩辅助)
- golden/moved/missed 三态视觉:
  - golden = 淡紫底色（当前活跃高可见区）
  - moved = 紫实线框 + 淡紫底 + mp-box-pop 弹出动画
  - missed(盲区) = 按代价分级: ≥0.7 高代价 = 红实底框 + 红底 + 百分比角标;
    <0.7 低代价 = 红虚细线描边

---

## 交互法则

### 1. 门禁式解锁 (Gated Unlock)

每一步完成**前提条件**才解锁下一步。不是建议——是硬约束:
- Step 2 解锁条件: menu !== null
- Step 3 解锁条件: personas !== null
- Step 4 解锁条件: calibration.fit >= 0.85（⭐ 门禁）

UI 传达:未解锁 step = 灰底 + 不可点 + 无 hover 效果 + opacity 0.6。
这给产品一种"严谨仪器"的气质——**不是你想看哪就看哪,是必须走完前面的验证。**

### 2. 单一下一步不变式 (Single Next-Step Invariant)

同屏至多一个推进入口。StepFooter 和 ContinueCue 必须在同一个 `cueVisible` 判断
上协同:
- 本段未完成 → StepFooter 的"下一步"是唯一入口,ContinueCue 不渲染
- 本段刚完成 → ContinueCue 出现在结果区下方（上下文位置,带下一段标题）
  + StepFooter 的"下一步"淡出让位（opacity→0,visibility:hidden,pointer-events:none）

用户**不必**回到右下角找按钮——完成结果就地推进。这叫"Fitts 友好的上下文推进入口"。

### 3. 空白态预告 (Ghost Skeleton)

每个步骤的初始空白态不是一张空卡片——底层铺 ghost 轮廓（虚线卡 + 骨架条）,
预告"数据即将出现在这里"。CTA 按钮压在骨架中央,白色放射状雾遮保证按钮区对比度。
Ghost 骨架 `aria-hidden` + `pointer-events-none`,纯装饰不挡交互。

### 4. 可解释性标签

每个外部数据字段必须标注来源:
- `owner_input` = 老板手动录入 → UI 显示"老板录入"角标
- `ocr` = 模型识别 → 显示 OCR 置信度或来源
- `pos_sync` = POS 系统同步 → 显示同步时间

成本、价格这些商业敏感字段尤其必须标——"菜单上印不出成本"是真实业务约束,
UI 要反映它,不假装数据唾手可得。

### 5. 无网络优雅降级

产品必须在断网时可用（演示/demo 场景必需）:
- 打包冻结的 fixture 数据集进前端（`fixtures/` 目录）
- 后端不可用时自动降级到本地 fixture,TopBar 显示"offline fixture"灰色 badge
- 所有字体 `@font-face` 本地打包（woff2）,零 CDN 依赖
- 确定性计算全部放前端（`lib/simulate.ts`, `lib/calibrate.ts`）——纯 TS,不调后端

---

## 文案规则

### 语言域分离

- **营销层**（hero/CTA/品牌）: 英文——对接国际化,拉丁字排版尺度更好控制,
  且产品定位是美国中餐馆等出海场景
- **产品 UI**（按钮/步骤/标签/数据表）: 中文——答辩观众/内部用户读得快,
  且数据结构本身就是中文菜单
- **数据字段名**: 英文 camelCase（代码层）,UI 展示时映射为中文标签

### 反 AI slop 文案戒律

- ✅ 用「」引号,不用 ""（中文排印规范）
- ✅ 数字用 tabular-nums（`.tnum`）,金额/百分比不跳位
- ✅ 按钮文案 = 动词 + 对象：「导入菜单」「生成 Persona」「应用建议」
- ❌ 禁止:"解锁XX新可能""让XX更XX""一键XX"——工程黑话/增长黑话不是产品文案
- ❌ 禁止:每个标题配 icon emoji——**别配**
- ❌ 禁止:base_p → 在 UI 里叫"点单意愿"不叫 base_p;JSD → 叫"拟合度"不叫 JSD;
  工程术语留给代码,产品 UI 用老板能懂的词

### 状态徽标文案

```ts
good → "良好" (品牌紫实心)
warn → "注意" (白底+灰描边)
risk → "风险" (红底+红字)
calibrated: false → "免校准快检 · 完整能力在校准沙盒"
offline → "offline fixture"
```

---

## 代码实现指南

### 状态管理

用 React Context + useState（不引入 Redux/Zustand）。一个 `useDemo()` hook
暴露所有状态 + action 方法（`doImport`, `goStep`, `doCalibrate` 等）。

`busy` 标志: 调后端/跑计算时设 true,禁用所有操作按钮。
`offline` 标志: 后端不可用时自动设 true,切 fixture 数据 + UI badge。

### 分镜定义 (STEPS)

```ts
export const STEPS = [
  { n: 1, key: "import",    title: "菜单导入",   sub: "OCR → 结构化" },
  { n: 2, key: "personas",  title: "Persona 生成", sub: "评价聚类" },
  // ...
] as const;
```

分镜元数据集中定义,Shell、Flow、StepSidebar 都消费同一份 `STEPS`——
新增步骤只改一处。

### 动画实现

用纯 CSS `@keyframes` + class 切换（不用 framer-motion 等库——减少依赖、
保证断网可用）。每个入场 class 在 `globals.css` 定义一次,组件通过
`key={step}` 触发重播。

```tsx
// 分镜切换 = React key 改变 → 组件卸载/重挂 → CSS animation 重播
<div key={step} className="mp-scene-enter">
  <Scene />
</div>
```

**禁止**在 JS 里写 setTimeout 做动画编排——CSS animation-delay + animation-fill-mode
控制时间轴,确定性、可预测。

### 确定性 vs AI 的视觉区分

在架构页或组件页,用三色 legend:
- 紫色 chip = LLM 做的事（OCR / Persona / base_p）
- 深色 chip = 确定性代码做的事（校准 / 采样 / 位置物理）
- 灰色 chip = 数据层（评价库 / 案例库）

这是产品可解释性的 UI 表达——不是装饰。

---

## 明确不做（硬约束清单）

这些约束来自设计 spec 的最终验收标准——违反任何一条 = 视觉验收不通过:

| 禁止 | 原因 |
|------|------|
| 暗色主题 / dark mode | 亮底硬约束，投影环境更稳 |
| 响应式 / 移动端适配 | 产品面向桌面端 / 投屏演示 |
| 花式页面切换动画 | 淡入即可，不分散注意力 |
| CDN 字体 / 图标 | 全部本地打包 woff2，断网可放 |
| 品牌紫做渐变按钮 | 品牌紫只用纯色 `#592bce`，hover **暗化**（不渐变、不增亮） |
| Emoji 作图标 | 用 CSS 几何 / SVG / Chip 代替 |
| `base_p` / `JSD` / `SSE` 等工程术语出现在 UI 文案 | 全部映射为中文产品文案（"点单意愿"/"拟合度"/"实时轨迹"） |
| SVG 手画人物 / 食物 | 有真图就用真图，没真图用诚实 placeholder |
| 为评分/PRD 自证的文案 | 痛点用生活事实立住，故事顺带证明价值，不喊"命中评分项" |
| 重阴影 / 描边堆叠 | 阴影轻（`--shadow-soft`），靠留白和字号对比制造层次 |

---

## 参考实现

本 skill 的设计 DNA 提取自 MenuPilot 前端生产代码。如需查看完整实现,
这些文件随 skill 打包在 `references/` 目录下（可在任何项目里阅读,不依赖原始项目路径）:

| 文件 | 内容 |
|------|------|
| `references/color-tokens.md` | 完整 CSS 自定义属性 + 语义色常量表 + 品牌渐变 |
| `references/motion-system.md` | 缓动曲线 token + 全部 @keyframes + reduced-motion 规则 |
| `references/component-patterns.md` | 关键组件的精简实现模式（ContinueCue/StepFooter 协作、Stepper 门控、GhostScaffold、轮换词） |
| `references/layout-patterns.md` | Master-detail 网格、EntryHero 进场态、MenuCanvas 3×3 画布 + 三态视觉 |
| `references/deck-building.md` | **用 MenuPilot token 做幻灯片**——deck 骨架、排版约束、字体打包、PDF/PPTX 导出 |

需要时 `Read` 对应文件获取可直接使用的代码片段。不必全读——按需查阅。

---

## 做幻灯片

本 skill 自带完整的 deck 制作能力（外壳 + 脚本冻自 huashu-design 生产管线）：

- **`assets/deck_index.html`** — 多文件 deck 拼接器（3D 概览墙 + 全屏演示 + 键盘翻页）
- **`assets/deck_stage.js`** — 单文件 deck 外壳 Web Component（auto-scale + slide counter + 打印 PDF）
- **`scripts/export_deck_pdf.mjs`** — HTML→PDF 一键导出（Playwright 截图合并）
- **`scripts/export_deck_pptx.mjs`** + **`scripts/html2pptx.js`** — HTML→可编辑 PPTX（需按 4 条硬约束写 HTML）

详细用法见 `references/deck-building.md`。核心原则：**HTML deck 是永远默认的基础产物**——PDF/PPTX 都是从它一行命令导出的快照。做幻灯片时视觉 token 统一用本 skill 定义的颜色/字体/动效约束，保证 PPT 和产品 UI 无风格跳变。
