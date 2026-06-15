# menupilot-design

MenuPilot 产品 UI/交互设计系统 —— 构建 SaaS 向导型产品界面的完整设计语言。


**一句话**:日光精密仪器美学（亮底、克制品牌紫、确定性动效语法）——做产品 UI 和幻灯片共用一套视觉 token。

## 安装

**直接对 Claude Code 说：**

> 帮我安装 menupilot-design-skill。请把 https://github.com/unirain/menupilot-design-skill.git 克隆到 ~/.claude/skills/menupilot-design，安装完成后检查 SKILL.md、assets/、references/ 是否存在。

**直接对 Codex (OpenAI) 说：**

> 帮我安装 menupilot-design-skill。请把 https://github.com/unirain/menupilot-design-skill.git 克隆到 ~/.codex/skills/menupilot-design，安装完成后检查 SKILL.md、assets/、references/ 是否存在。

### 手动安装

#### Claude Code

```bash
# 项目级（仅当前项目可用）
git clone https://github.com/unirain/menupilot-design-skill.git \
  .claude/skills/menupilot-design

# 全局（所有项目可用）
git clone https://github.com/unirain/menupilot-design-skill.git \
  ~/.claude/skills/menupilot-design
```

Claude Code 启动时自动发现 `SKILL.md` 并注册。无需额外配置。

更新：`cd .claude/skills/menupilot-design && git pull`

#### Codex (OpenAI)

```bash
# 克隆到 Codex 的 skills 目录
git clone https://github.com/unirain/menupilot-design-skill.git \
  .codex/skills/menupilot-design

# 或全局安装
git clone https://github.com/unirain/menupilot-design-skill.git \
  ~/.codex/skills/menupilot-design
```

如果 Codex 版本不支持 `skills/` 目录，将 SKILL.md 作为项目指令引入：

```bash
# 方式 B：直接拷贝为主指令文件
cp .codex/skills/menupilot-design/SKILL.md .codex/instructions/menupilot-design.md
```

更新：`cd .codex/skills/menupilot-design && git pull`

## 触发条件

构建以下类型界面时自动触发：

- 多步向导（wizard）、渐进披露流程
- AI 工具产品界面、数据分析仪表板
- master-detail 工作台
- 带"校准/验证闭环"的 B2B 工具
- 需要"亮底 + 单品牌紫 + 克制动效"美学的产品原型
- **用这套视觉 token 做幻灯片**（自带 deck 外壳 + PDF/PPTX 导出脚本）

## 使用示例

把下面的话直接发给 Claude Code，skill 会自动触发：

**建一个向导型工具：**

> 帮我做一个 AI 营销文案生成器，分3步——输入产品信息 → AI 生成变体 → 预览导出。风格要干净亮底、克制品牌紫，像精密仪器。

**搭一个数据看板：**

> 帮我做一个 SaaS 仪表板，左边是菜单列表（master），右边是详情面板（detail），数据区用衬线字体展示分析结果，和产品 UI 区分开。

**用这套设计语言做幻灯片：**

> 帮我用 MenuPilot 的视觉 token 做一份融资路演 deck，5页，亮底 + 品牌紫 #592bce，不要暗色背景。

**快速原型一个 B2B 工具：**

> 帮我快速原型一个 SEO 审计工具界面，有校准/验证步骤，每次只展示一个下一步按钮，未解锁的步骤灰色不可点。

**只要某个组件/模式：**

> 帮我做一个 onboarding wizard 的步骤栏——左侧竖向、圆点状态 + 连接线、完成打勾、当前高亮品牌紫。

## 内容

```
menupilot-design/
├── SKILL.md                      # 设计DNA主文件（549行）
│   ├── 核心哲学                    # 日光精密仪器 · 渐进披露 · 双视觉域 · AI评内容+代码管物理
│   ├── 视觉token                  # 完整色板/字体栈/间距/圆角/阴影/动效语法
│   ├── 组件体系                    # 分层架构 + 原子API + 单一下一步不变式
│   ├── 交互法则                    # 门禁式解锁 · Ghost空白态 · 两段式揭幕 · 可解释性标签
│   ├── 布局模式                    # Master-detail · EntryHero · 3×3网格画布
│   ├── 文案规则                    # 语言域分离 · 反AI slop · 状态徽标
│   └── 明确不做                    # 10条硬约束（暗色/响应式/花式动画/emoji/工程术语...）
├── assets/
│   ├── deck_index.html             # 多文件deck拼接器（3D概览墙 + 全屏演示）
│   └── deck_stage.js               # 单文件deck外壳Web Component（auto-scale + 打印PDF）
├── references/
│   ├── color-tokens.md             # 完整CSS变量 + Persona三色 + 菜单纸面色 + 品牌渐变
│   ├── motion-system.md            # 缓动曲线 + @keyframes + 按钮darken ladder + reduced-motion
│   ├── component-patterns.md       # 关键组件实现模式（ContinueCue/Stepper/Ghost/轮换词...）
│   ├── layout-patterns.md          # Master-detail代码 + MenuCanvas 3×3 + 双视觉域
│   └── deck-building.md            # 用MenuPilot token做幻灯片 · 全流程（排版/字体/PDF/PPTX导出）
└── scripts/
    ├── export_deck_pdf.mjs          # HTML → PDF 一键导出
    ├── export_deck_pptx.mjs         # HTML → 可编辑PPTX（需4条硬约束）
    └── html2pptx.js                 # DOM → PowerPoint 翻译引擎
```

## 设计原则速览

- **亮底是硬约束** —— 不做暗色主题，页面底色 `#f9fafb`（neutral-50）
- **单品牌紫贯穿** —— 唯一强调色 `#592bce`，按钮 hover **暗化**（不增亮、不渐变）
- **Persona 三色与品牌紫解耦** —— 靛青 `#0E7490` / 琥珀 `#B45309` / 绿 `#15803D`
- **双视觉域** —— 产品 UI（sans-serif） ≠ 被分析对象（serif + 暖纸底色）
- **动效 ≤600ms** —— 服务叙事，不炫技。全部 CSS `@keyframes`，零 JS 动画库
- **prefers-reduced-motion 全部停掉** —— 不是"缩短"，是 `animation: none`
- **零 CDN 依赖** —— 字体 woff2 本地打包，断网可放

## 许可证

MIT
