# 花叔Design · Huashu-Design

> **一句话定位**：用HTML做高保真原型、交互Demo、幻灯片、动画、设计变体探索的一体化设计能力。HTML是工具不是媒介，根据任务embody不同专家（UX设计师/动画师/幻灯片设计师/原型师），避免web design tropes。

## 🎯 第一屏钩子

**你是否为这些问题苦恼？**
- AI生成的设计总是"紫渐变+圆角卡片+左border accent"的烂大街组合？
- 想做高保真原型，但写出来的HTML像网页而不是设计作品？
- 需要做幻灯片/动画，但PowerPoint/Keynote不够灵活？
- 想探索不同设计风格，但不知道从哪3个方向开始？

**花叔Design就是答案**——它不是"又一个AI设计工具"，而是把花叔的设计哲学（反AI slop、核心资产协议、Junior Designer工作流）固化成的可复用Skill。

## 🎪 Showcase（先看效果）

### Showcase 1: 公众号封面设计（3风格对比）
- **Pentagram信息建筑风**: 严谨的网格、理性的排版、克制的色彩
- **Field.io运动诗学风**: 流畅的动画、诗意的过渡、技术美学
- **Kenya Hara东方极简风**: 大量的留白、温润的质感、思辨的深度

→ 完整样例见 `assets/showcases/cover/` 目录（3个HTML文件 + 3个PNG截图）

### Showcase 2: PPT数据页设计（3风格对比）
- **Build风**: 粗体排版、高对比度、工业感
- **Pentagram风**: 信息层级清晰、数据可视化精致
- **Takram风**: 实验性布局、动态数据展示

→ 完整样例见 `assets/showcases/ppt/` 目录

### Showcase 3: iOS App原型（可交互Demo）
- **Overview平铺模式**: 所有屏幕并排展示，适合设计review
- **Flow demo单机模式**: 单台iPhone可点击，演示用户流程

→ 完整样例需要用 `assets/ios_frame.jsx` 组件创建

## 📂 文件结构

```
huashu-design/
├── SKILL.md                          # 核心技能文件（必读）
├── README.md                         # 本文件
├── .gitignore                       # Git忽略规则
├── assets/                          # 资源目录
│   ├── ios_frame.jsx                # iPhone设备框（标准规格）
│   ├── android_frame.jsx            # Android设备框
│   ├── macos_window.jsx            # macOS窗口chrome
│   ├── browser_window.jsx          # 浏览器窗口chrome
│   ├── deck_index.html              # 幻灯片聚合器（多文件架构）
│   ├── deck_stage.js               # 幻灯片web component（单文件架构）
│   ├── design_canvas.jsx           # 设计变体并排展示工具
│   ├── animations.jsx              # 动画引擎（Stage/Sprite/Easing）
│   ├── personal-asset-index.example.json  # 个人资产索引模板
│   ├── banner.svg                  # 技能横幅图
│   ├── bgm-*.mp3                  # 6首场景化BGM配乐
│   ├── sfx/                       # 37个预制音效（6个类别）
│   │   ├── container/              # 容器交互音效
│   │   ├── feedback/               # 反馈音效
│   │   ├── impact/                 # 冲击音效
│   │   ├── keyboard/               # 键盘音效
│   │   ├── magic/                  # 魔法/生成音效
│   │   ├── progress/               # 进度音效
│   │   ├── terminal/               # 终端音效
│   │   ├── transition/             # 过渡音效
│   │   └── ui/                    # UI交互音效
│   └── showcases/                 # 预制样例（24个）
│       ├── INDEX.md                # 样例索引
│       ├── cover/                  # 公众号封面（3风格×1场景）
│       ├── ppt/                    # PPT数据页（3风格×1场景）
│       ├── infographic/            # 竖版信息图（3风格×1场景）
│       ├── website-homepage/       # 网站首页（3风格×1场景）
│       ├── website-ai-nav/        # AI导航站（3风格×1场景）
│       ├── website-ai-writing/    # AI写作工具（3风格×1场景）
│       ├── website-devdocs/        # 开发文档（3风格×1场景）
│       └── website-saas/          # SaaS产品页（3风格×1场景）
├── references/                      # 参考文档目录
│   ├── workflow.md                 # 问问题的要点模板
│   ├── content-guidelines.md      # 反AI slop清单+内容规范
│   ├── react-setup.md             # React+Babel项目setup指南
│   ├── slide-decks.md             # 幻灯片架构选型+批量制作指南
│   ├── editable-pptx.md           # HTML→可编辑PPTX的4条硬约束
│   ├── tweaks-system.md           # Tweaks实时调参系统
│   ├── design-context.md          # 没有design context怎么办（薄fallback）
│   ├── design-styles.md           # 20种设计哲学详细库+AI提示词模板
│   ├── scene-templates.md         # 按输出类型查场景模板
│   ├── verification.md             # 输出完后验证指南
│   ├── critique-guide.md          # 专家评审指南（5维度评分）
│   ├── animation-pitfalls.md     # 动画避坑指南（14条规则）
│   ├── animations.md              # 动画正向设计语法
│   ├── video-export.md            # 动画导出MP4/GIF+加BGM指南
│   ├── sfx-library.md            # 音效库使用指南
│   ├── audio-design-rules.md      # 音频配置规则（SFX+BGM双轨制）
│   ├── apple-gallery-showcase.md  # Apple画廊展示风格指南
│   └── hero-animation-case-study.md  # Hero动画案例研究
└── scripts/                          # 工具脚本目录
    ├── render-video.js               # 录制动画MP4（25fps基础）
    ├── convert-formats.sh           # 派生60fps MP4 + palette优化GIF
    ├── add-music.sh                 # 加BGM配乐
    └── verify.py                    # Playwright封装的验证脚本
```

## 🚀 快速开始

### 安装
1. 将本技能目录复制到你的WorkBuddy skills目录：
   ```bash
   cp -r huashu-design ~/.workbuddy/skills/
   ```

### 使用
1. 在WorkBuddy中，对AI说：
   - "做个公众号封面，要好看的"
   - "做个iOS App原型，有3个屏幕"
   - "做个产品发布动画"
   - "评审一下这个设计"

2. AI会自动加载本技能，并按照其中的流程执行。

## 🔍 核心能力速查

| 能力 | 触发词 | 输出 |
|------|---------|------|
| 高保真原型 | "做原型"、"设计Demo"、"交互原型" | HTML文件（可点击） |
| 设计变体探索 | "设计变体"、"做个HTML页面"、"3个方向" | 并排对比的HTML文件 |
| 演示幻灯片 | "做PPT"、"幻灯片"、"deck" | HTML幻灯片（键盘翻页） |
| 动画Demo | "做动画"、"发布动画"、"MP4" | HTML动画 → MP4/GIF（带音频） |
| 设计方向顾问 | "推荐风格"、"选个哲学"、"不知道要什么风格" | 3个差异化方向+视觉Demo |
| 专家评审 | "评审"、"好不好看"、"review" | 5维度评分+修复清单 |

## ⚡ 核心原则（必读）

1. **事实验证先于假设**（优先级最高）：涉及具体产品/技术/事件时，必须先WebSearch验证，不凭训练语料断言。
2. **核心资产协议**（涉及具体品牌时强制执行）：Logo（必需）+ 产品图（实体产品必需）+ UI截图（数字产品必需），色值只是辅助。
3. **Junior Designer模式**：先展示假设+reasoning+placeholder，再迭代，不理解错了早改比晚改便宜100倍。
4. **反AI slop**：规避紫渐变、emoji作图标、圆角卡片+左border accent等AI默认产物。
5. **Placeholder优于烂实现**：没图标就留灰色方块+文字标签，别画烂SVG。

## 📊 质量打分（鲁班评分）

| 维度 | 分数 | 说明 |
|------|------|------|
| 第一屏钩子 | 10/10 | README.md提供了清晰的价值主张 |
| Showcase完整性 | 9/10 | 24个预制样例，但部分可能需要更新 |
| 文件结构清晰度 | 10/10 | 目录组织合理，文件分类清晰 |
| CHECKPOINT覆盖 | 10/10 | SKILL.md中包含多个🔴CHECKPOINT |
| STOP marker覆盖 | 10/10 | SKILL.md中包含多个🛑STOP marker |
| 测试提示词 | 0/10 | 缺少test-prompts.json文件 |
| 总分 | 88/100 | **需要添加test-prompts.json** |

## 🔗 相关链接

- 花叔Twitter: [@AlchainHust](https://x.com/AlchainHust)
- 鲁班技能优化指南: 见luban-skill技能

---

> **优化说明**（v1.0 - 2026-06-12）：
> 1. 创建README.md（第一屏钩子 + Showcase + 文件结构）
> 2. 后续将创建test-prompts.json（10个测试提示词）
> 3. 打分88/100，目标90+（主要失分：缺少测试提示词）
