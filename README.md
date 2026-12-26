# Anti-AI-Flavor IELTS Writing Surgeon

> **反 AI 味雅思大作文（Task 2）交互式逻辑教练与表达兜底 Skill**  
> 不打分、不说教、不通篇重写、不堆假难词——先帮你把逻辑链拆透跑通，再把表达擦亮。

---

## 为什么做这个 Skill？

用普通 AI 改雅思大作文，几乎必然踩中三个坑：
1. **越权打分 + 彩虹屁说教**：动辄估个虚高分数，再附一句“整体有深度但词汇可以更丰富”的废话；
2. **辞典换皮 + 油腻 AI 味**：把原本自然的句子硬改成满屏 *delve, tapestry, paramount, myriad, double-edged sword, cognitive optimization paradigm*；
3. **通篇代写 + 弱模型翻车**：尤其是挂载 DeepSeek、豆包或其它英语表达品味较弱的模型时，只要放任 AI 直接改写英文段落，写出来的东西不仅失去作者原意，还会变得极度机械。

**`ielts-writing-surgeon` 的破局方式很直接**：把 AI 从“越权代笔”锁死为**“先逻辑、后语言”的交互式逻辑教练**——首轮只抽 `A → B → C → D` 骨架、藏起答案做启发追问、严禁代写英文；等逻辑彻底闭环，再按需做原地纵深推进与克制的表达兜底。

---

## 六大核心教学原则

1. **只做逻辑教练与表达兜底，绝不越权当考官或代笔**  
   不打分、不说教、保留作者主权；用户只丢题目、零思考时拒绝直接吐范文，先引导给出初步提纲。
2. **“先逻辑、后语言”的两阶段交互闭环（防弱模型失控）**  
   - **阶段一（纯逻辑层，禁改写、藏答案）**：把段落剥离为 `A → B → C → D` 请用户核对原意 → 检查概念边界（防偷换概念）→ 指出疑似漏前提/漏 signpost 的箭头并留白追问 → 探询卡点；
   - **阶段二（按需推深 + 闭环校验 + 语言兜底）**：仅当用户反馈“想不下去 / 太浅”时，**保留原观点不动，沿着因果机制往前推深 1–2 步**（绝不干巴甩 3 个无关模板骨架）；逻辑跑通后再清基础硬伤与给精准表达备选。
3. **连接词“前提优先”两步法**  
   先查相邻两句是否漏前提——漏前提必须补前提；前提闭环后再看真实逻辑关系：关系匹配时 *Furthermore / Moreover / In addition / In conclusion* 可用作安全保底，错配必纠，自然衔接（回指、旧信息接新信息、因果推进）为高阶追求。
4. **词汇唯一尺子：不可替代的精准度**  
   只能用专业术语才能界定清楚的概念，果断用术语；能用高中/四级常用词、地道搭配或形象表达说清的，坚决拒斥辞典换皮词与空心名词化黑话（如用 *protecting uninterrupted deep focus* 替代油腻套话，拒绝硬憋 *cognitive optimization paradigm*）。
5. **考场举例法则：第 5 步坐标 + 零数据铁律 + 选例精度双路径**  
   论证走到 `A → B → C → D → [E]` 时，太啰嗦就把第 5 步换成 1 句精炼 example，论证尚差收口就在第 5 步补 1 句 example；**绝对禁止编造统计数据/虚假研究**，只用**假设性论证**或 **Subtype 范畴细化**（如“外来务工人员 → 农民工”）。面对知识盲区不靠 AI 炫技硬塞冷门专有名词，优先教用**特征限定型 Subtype** 锁死边界（零知识门槛），撞进个人擅长领域时再调用精准特例。
6. **双备考入口 + 反机械找茬护栏**  
   既支持发英文段落走完整两阶段训练，也支持备考时间紧、不爱写全文的考生直接丢中文/英文粗提纲，高密度完成**概念切割 + 过逻辑 + 聊开头 + 攒 3–5 个精准话题词**；全程先抓总—分结构与段尾扣题、尊重原文每个限定词、绝不估分、没真断层绝不硬找茬。

---

## 仓库目录结构

```text
ielts-writing-surgeon/
├── SKILL.md                                   # 核心技能指令（Agent 自动加载 / 网页端可直接复制）
├── references/                                # 按需加载的配套教学参考库
│   ├── logic-coaching-patterns.md             # 跳步启发话术、概念切割、原地推深与第 5 步举例病例库
│   ├── anti-ai-vocab-and-cohesion.md          # 精准度判别尺、AI 套话黑名单与自然衔接工具箱
│   └── outline-mode-guide.md                  # 仅题干引导与轻量提纲考前过招流程
├── evals/
│   └── evals.json                             # 5 组覆盖全场景的测试集与验收断言
├── LICENSE                                    # MIT License
└── README.md
```

---

## 安装与使用方式

### 方式 1｜在 Agent 平台中作为标准 Skill 使用（Antigravity / Claude Code / Codex / OpenClaw 等）

将本仓库克隆或复制到本地全局 Skills 目录即可自动识别：

```bash
git clone https://github.com/Chuxingxing701/ielts-writing-surgeon.git ~/.agents/skills/ielts-writing-surgeon
```

安装后，直接像平时一样对话即可触发，例如：
- **全段精修**：直接贴出雅思大作文题目 + 你写的英文段落，说“帮我看看这段逻辑有没有跳步”；
- **轻量提纲过招**：贴出题目 + 你的中文粗提纲，说“时间紧不写全文了，帮我过一下逻辑、聊聊开头顺便攒几个精准话题词”。

### 方式 2｜在网页端大模型中直接使用（DeepSeek / 豆包 / ChatGPT / Gemini）

1. 打开仓库根目录的 [SKILL.md](./SKILL.md)，复制正文粘贴到对应平台的**系统提示词 / 自定义指令 / 智能体设定**中；
2. 若平台支持上传知识库附件，可将 `references/` 下的 3 个 Markdown 文件一并上传作为参考库；
3. 开始对话时直接发送你的英文段落或中文提纲即可（由于首轮锁死了“禁代写、先抽 `A→B→C→D`”，即使在轻量模型上也能稳定发挥）。

---

## 效果对比速览（为什么它和普通 AI 不一样）

> **场景**：学生写了“远程办公省去每天 2 小时通勤，因此员工效率大幅提升，公司产出增长”。

- **普通 AI**：直接给你打个“6.5 分”，然后通篇重写成 *“In today's fast-paced society, remote work plays a paramount role in delving into cognitive optimization...”*，顺手编一个“某调查显示 78% 员工效率提升”。
- **IELTS Writing Surgeon（第 1 轮）**：
  1. 先剥离出 `A（省去通勤）→ B（效率大幅提升）→ C（公司产出增长）`，请你确认是否符合原意；
  2. 不直接给答案，而是追问：“**A → B** 之间，省下来的通勤时间为什么一定会转化成工作效率，而不是用来多睡或刷手机？这里是不是把你默认成立的前提省掉了？”
  3. 顺手问你有没有写不下去或觉得浅的地方；等你自己补出前提后，第 2 轮才帮你校验闭环并给出极简常用词备选（如 *preserving mental energy for focused work*）。

---

## Roadmap

- [x] Phase 1：六大教学核心原则与跨模型护栏定稿
- [x] Phase 2：`SKILL.md`、三套 `references/` 参考库与 `evals.json` 测试集编写
- [x] Phase 3：跨风格实测与迭代调优（含反机械找茬护栏与选例精度双路径）
- [x] Phase 4：GitHub 公开发布与社区病例扩充

---

## Free Web Tool & Ready-to-Use Band 8.0 Starter Kit

- **Free Online Anti-AI Slop Detector (Zero Sign-up, 100% Client-Side)**: Paste your IELTS Task 2 paragraph to red-pen 25+ examiner-trigger AI clichés & fake stats in 0.1s and copy a 1-click Stage-1 Logic Surgery prompt → **[Launch Free Detector (logicsurgeon.xyz)](https://logicsurgeon.xyz/detector.html)**
- **Exam-Ready Band 8.0 Starter Kit (Zero Coding / 2-Min Setup)**: Don't want to configure Agent Skills or assemble raw Markdown? Get the complete **Band 8.0 IELTS Writing Surgeon Starter Kit** (`1-Click Setup Pack` for ChatGPT Custom GPT / Claude Projects / Gemini Gems / Free DeepSeek + `7-Page Visual Band 8.0 Playbook PDF` + `1-Page Printable 60-Second Pre-Exam Checklist` + all 3 pre-packaged Knowledge Files) → **[Get the Starter Kit on LogicSurgeon Studio ($19.90, launch code `BAND8` takes $3 off)](https://www.creem.io/product/prod_70LSa9IyplS6rWWl6kpRXo?discount_code=BAND8)**

