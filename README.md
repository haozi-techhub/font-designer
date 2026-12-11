# Font Designer Skill (`font-designer`)

> **让 AI 成为你的专属字体美术指导** — 提炼自 169 套精选艺术字与手写书法作品的 **Agent Skill**，支持中文、英文及中英混排艺术字设计，自动匹配你的海报、HTML 网页色调与整体设计气质，支持**零抠图无缝叠字**与**逐字视觉防错字校验**。

---

## ✨ 生成效果预览（Showcase）

以下全部由 `font-designer` Skill 结合内置 Style DNA 与英雄参考图直接生成，并经逐字视觉 QA 验证：

| 胶片文艺片头字（04 + 01 混搭） | 情绪氛围手写（01 + 04 混搭） | 清雅国风毛笔行草（02 + 03 混搭） |
| :---: | :---: | :---: |
| ![晚风吹过旧夏日](examples/old-summer-breeze.jpg) | ![夏日私奔](examples/summer-escape.jpg) | ![大雪飞扬](examples/heavy-snow-flying.jpg) |
| **晚风吹过旧夏日 / OLD SUMMER BREEZE** | **夏日私奔 / SUMMER ESCAPE** | **大雪飞扬 / DA XUE FEI YANG** |

---

## 🎯 核心特性

- **零门槛三通道交互，不用背任何风格编号**
  - **丢海报 / 丢 HTML**：自动读取你的图片或 `.html` / `.css`，提取背景明暗、主色/点缀色 HEX 与视觉气质，自动匹配最和谐的字体风格和字色。
  - **说大白话**：直接说“温柔一点的手写”“电影感片头”“霸气毛笔字”，自动映射对应风格或给出 2–3 个直觉化选项。
  - **精准直出**：指定风格、色调和比例，一步出图。
- **双轨驱动（Style DNA + 干净英雄参考图）**
  - 每套风格都拆解了字形骨架、起收笔、飞白肌理、中英混排规范与配色禁忌，并配以去除 UI 杂质的精裁参考图，告别“抽盲盒”和僵硬电脑字库感。
- **海报 & HTML 零抠图无缝叠字**
  - 手写/毛笔字的枯笔飞白和毛糙边缘最怕抠图发白。Skill 内置**纯黑底 (`#000000`) + 滤色 (`mix-blend-mode: screen`)** 与 **纯白底 (`#FFFFFF`) + 正片叠底 (`mix-blend-mode: multiply`)** 双方案，1 行 CSS 或 1 个图层模式即可无损融合。
- **强制逐字视觉自检（Visual QA）**
  - 生成后自动调用视觉检查核对每一个汉字笔划与英文字母，杜绝缺笔少划、AI 乱码和参考图残留水印。

---

## 🎨 内置 7 大字体风格库

| 编号 | 风格名 | 风格气质与核心特征 | 典型适用场景 | 风格预览 |
| :---: | :--- | :--- | :--- | :---: |
| **01** | **情绪氛围手写**<br>`moody-handscript` | iPad 干笔刷连笔、自然呼吸错落、中英/拼音自然混排（如 `白kai水`）、微缩衬线拼音 | 封面图、歌单、小红书情绪图、手写 ID | ![](references/heroes/01-moody-handscript-a.png) |
| **02** | **清雅国风行草**<br>`poetic-ink-calligraphy` | 现代文人行草、清瘦狼毫笔锋、克制飞白、宣纸大留白 + 极细衬线英文与朱红小印 | 节气海报、茶饮/文创品牌、散文书封、国风视觉 | ![](references/heroes/02-poetic-ink-a.png) |
| **03** | **暗黑苍劲狂草**<br>`epic-wild-brush` | 厚重干笔枯笔飞白、刀锋硬朗转折、古金/赤红/骨白高反差、史诗压迫感 | 电影/游戏片名、武侠国潮大片、热血主视觉 | ![](references/heroes/03-epic-wild-brush-a.png) |
| **04** | **电影剧集片头字**<br>`cinematic-story-title` | 粗粉笔/干马克笔、多行大小咬合错落、**1 处极简图形融字**、手写斜英文副标 | 影视/Vlog 片头、播客封面、活动主标题 | ![](references/heroes/04-cinematic-story-a.png) |
| **05** | **元气日系手绘**<br>`playful-indie-doodle` | 粗蜡笔/圆润马克笔、俏皮跳跃倾斜、夸张大弧线托底、可爱小星芒涂鸦 | 甜品/宠物/生活 Vlog、市集音乐节、青春潮牌 | ![](references/heroes/05-playful-doodle-a.png) |
| **06** | **先锋细锋拉丝**<br>`ethereal-ribbon-sharp` | 极细拉丝长尾、失重星群错落、星芒/行星环细丝、电光青/品红/冰蓝冷冽微光 | 音乐专辑封面、幻想/二次元企划、高辨识度 ID | ![](references/heroes/06-ethereal-ribbon-a.png) |
| **07** | **水彩晕染光晕**<br>`luminous-watercolor-glow` | 潇洒流畅行书、通透水彩渐变与柔光呼吸、底部飘逸红/金牵丝 | 恋爱/季节主题海报、香氛美妆、浪漫电影散景 | ![](references/heroes/07-luminous-glow-a.png) |

### ✍️ 手写风格 5 维速选
如果你最喜欢**手写感**，可以直接说以下任意一种气质：
- **温柔治愈手写**（`01`） · **电影片头手绘**（`04`） · **软萌元气手写**（`05`） · **潇洒水彩/行书手写**（`07`/`02`） · **锐利个性拉丝手写**（`06`）

---

## 🚀 安装方式

将本仓库克隆到你的 Agent 全局 Skills 目录即可自动生效：

### Antigravity / Gemini CLI
```bash
git clone https://github.com/haozi-techhub/font-designer.git ~/.gemini/config/skills/font-designer
```

### Claude Code / Codex / 通用 Agent（`~/.agents/skills`）
```bash
git clone https://github.com/haozi-techhub/font-designer.git ~/.agents/skills/font-designer
```

> 也可以直接克隆到任意本地目录后，用 `ln -s` 软链接到上述目录，方便随时本地迭代修改。

---

## 💡 怎么使用（Prompt 范例）

### 方式 1：配你已有的海报或 HTML 网页（最推荐）
> - “看下我这个 `index.html` 的整体风格和色调，帮我做一个「夏日灵感库」的手写主标题，输出纯底方便我直接叠在页面上。”
> - “这是我刚做的海报 `[图片]`，帮我配一个契合整体色调和氛围的艺术字标题「逃离计划 / ESCAPE PLAN」。”

拿到纯底叠字图后，在 HTML/CSS 里直接 1 行代码无缝融合（无需手动抠图）：
```css
/* 深色背景页面 + 纯黑底亮色字 */
.hero-title-img { mix-blend-mode: screen; }

/* 浅色背景页面 + 纯白底深色字 */
.hero-title-img { mix-blend-mode: multiply; }
```

### 方式 2：说大白话，让它自动匹配
> - “帮我写一个「大雪飞扬」的毛笔字。”
> - “帮我做一张「晚风吹过旧夏日」，要胶片文艺感。”
> - “想给我的咖啡店做一个手写标题「慢半拍」，温柔治愈一点。”

### 方式 3：精准指定风格与混搭
> - “用 `font-designer` 做「山海皆可平 / BEYOND THE MOUNTAINS」，`03` 暗黑苍劲狂草，暗黑岩石肌理，古金色飞白，16:9。”
> - “用 `font-designer` 做「猫和咖啡馆 / CAT & CAFE」，`05` 元气日系手绘 + `04` 片头排版，在「猫」字里融一个小猫耳线条，纯黑底奶油白字，1:1。”

---

## 📁 目录结构

```text
font-designer/
├── SKILL.md                        # 主控工作流、三通道入口、配色对齐与视觉 QA 规范
├── README.md                       # 项目说明与效果展示
├── examples/                       # 实测生成效果样图
└── references/
    ├── style-index.md              # 7 大风格路由总索引与混搭配方
    ├── context-matching.md         # 大白话翻译、海报/HTML 色调提取与零抠图叠字指南
    ├── style-dna/                  # 7 套深度字体 Style DNA 文档
    └── heroes/                     # 14 张去 UI 干净英雄参考图
```

---

## 🛠 自定义扩展你自己的风格

1. 将新的干净字体参考图放入 `references/heroes/`；
2. 参照 `references/style-dna/` 的模板新建一份风格 DNA 文档；
3. 在 `references/style-index.md` 和 `references/context-matching.md` 中登记一行索引即可生效。
