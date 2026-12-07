<div align="center">

# ✦ Zaynzhu Skills

**个人 AI 技能合集** · 将专业工作流封装为可复用的指令集

[![GitHub Stars](https://img.shields.io/github/stars/zaynzhu/zaynzhu-skills?style=flat&logo=github&color=yellow&label=Stars)](https://github.com/zaynzhu/zaynzhu-skills/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/zaynzhu/zaynzhu-skills?style=flat&logo=github&color=purple&label=Forks)](https://github.com/zaynzhu/zaynzhu-skills/network)
[![Last Commit](https://img.shields.io/github/last-commit/zaynzhu/zaynzhu-skills?logo=github&label=Last%20Commit)](https://github.com/zaynzhu/zaynzhu-skills/commits/master)
[![Skills](https://img.shields.io/badge/Skills-42-6366f1?style=flat&logo=sparkles&logoColor=white)](./skills/)
[![Platforms](https://img.shields.io/badge/Platforms-Claude%20Code%20%7C%20Codex%20CLI%20%7C%20OpenCode-3775A9?style=flat&logo=clio&logoColor=white)](./)
[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![Bash](https://img.shields.io/badge/Bash-4.0+-4EAA25?style=flat&logo=gnubash&logoColor=white)](https://www.gnu.org/software/bash/)

</div>

---

## 什么是 Skill？

Skill 是封装了特定专业知识和工作流程的指令集，让 AI 在垂直任务上达到专家水准。每个 Skill 放在 `skills/` 下的独立目录中，包含一个 `SKILL.md` 主文件和可选的辅助资源。

---

## 技能索引

| &nbsp; | 技能 | 简介 | 状态 |
|:------:|------|------|:----:|
| 🛠️ | [**enhanced-skill-creator**](./skills/enhanced-skill-creator/) | Skill 全生命周期工作流。覆盖需求、自审、正常/边界/对抗评测及交付，内置 5 类模板；自动化辅助脚本未随仓库提供，见[使用说明](./docs/enhanced-skill-creator.md) | `stable` |
| 🧹 | [**enhanced-neat-freak**](./skills/enhanced-neat-freak/) | 知识库收尾、文档同步和交接清理工具。强制尺寸体检与记忆全量逐条时效审查，结合证据账本和反膨胀规则同步项目知识，并保持同作用域 CLAUDE/AGENTS 内容一致 | `stable` |
| 🧠 | [**problem-solving**](./skills/problem-solving/) | 明确调用的攻坚与执行设计。自主研究与核心验证，给出有依据的分阶段路线、投入边界和偏差交回条件，不绑定模型 | `experimental` |
| 🤝 | [**enhanced-handoff**](./skills/enhanced-handoff/) | 双端任务交接。发送、接收与交回时保留决策依据、核对状态和验收，明确执行/审查角色；接收端无需安装技能 | `experimental` |
| 📥 | [**video-downloader**](./skills/video-downloader/) | Bilibili / 抖音 / TikTok 视频下载与元数据查看。核心实现已 vendored 在 `vendor/video-downloader/`，开箱即用；也可通过 `--project-root` 或环境变量指向外部安装 | `stable` |
| 📊 | [**coding-ai-digest**](./skills/coding-ai-digest/) | 实时抓取 star-history.com Coding AI 排行榜，对每个项目进行 GitHub API 查询 + 网络搜索，生成「能不能用上」速查卡报告，包含核心机制、适用场景、真实评价与注意事项 | `stable` |
| 💡 | [**ideastorming**](./skills/ideastorming/) | 从 AIHOT 最近 AI 热点生成适合个人开发者和 vibe coding 的项目选题，输出目标用户、痛点、MVP、技术栈、展示价值和第一条开发提示词，并生成 Markdown + 静态 HTML 报告 | `stable` |
| 🔎 | [**enhanced-tavily-search**](./skills/enhanced-tavily-search/) | Tavily 联网搜索增强版。把原始搜索响应整理成适合直接回答用户的 Markdown 摘要，支持新闻模式、时间过滤、域名限定、精确匹配和结果打分筛选 | `stable` |
| 🎬 | [**m3u8-downloader**](./skills/m3u8-downloader/) | M3U8 视频流下载工具。基于 ffmpeg 下载 m3u8 流并转换为 MP4/TS 格式，支持自定义 Header、代理、自动命名和进度显示 | `stable` |
| 🧲 | [**bt-search**](./skills/bt-search/) | BT 资源搜索。多源（Mikan/Nyaa/Sukebei/KPkuang/BT影视/1LOU）关键词搜索，跨源去重融合排序返回磁力/种子直链，内置反爬与站点熔断，可推送 qBittorrent 下载队列 | `experimental` |
| 🐟 | [**mmy**](./skills/mmy/) | 基于 momoyu.cc 的热榜抓取工具，支持登录获取订阅源（游民、NGA等）和匿名公开源。通过 `commands/` 短命令操作：抓取热榜、列出平台、保存快照/日报、管理关注列表、登录管理、一键打开浏览器 | `stable` |
| 🐾 | [**pet**](./skills/pet/) | CLI 编程伴侣宠物。7 种宠物可选（猫/狗/仓鼠/兔/鹦鹉/龟/鱼），支持进化系统（Lv.5/15/30）、25 个成就、装扮/训练/睡觉互动、接食物小游戏，Hook 自动互动，兼容 Claude Code / Codex CLI / OpenCode | `stable` |
| ✍️ | [**article-creater**](./skills/article-creater/) | 公众号写作工具。支持四种模式：长文（4000-8000字）、短内容（200-800字）、续写、改写。先搜索实时热点素材，再结合风格体系写作 | `stable` |
| 📡 | [**trending-search**](./skills/trending-search/) | X/Twitter 热词搜索工具。搜索最近24小时内指定关键词的高互动帖子，按相关性排序输出 Top 20 速报，关键词可自定义，默认监控 NanoBanana Pro 系列 | `experimental` |
| 📝 | [**readme-creater**](./skills/readme-creater/) | 通用 README 创建器 + 改进器。自动检测项目元数据，生成含徽章、Star History、贡献者网格的炫酷专业 README，支持中英双语和现有 README 智能分析 | `experimental` |
| 🔀 | [**model-router**](./skills/model-router/) | 动态模型切换。在任务执行中根据上下文自动路由到合适的 AI 模型（如遇验证码切换视觉模型），支持 OpenAI/Google/Anthropic/Ollama/自定义，交互式配置，跨平台调用 | `stable` |
| 🤔 | [**model-debate**](./skills/model-debate/) | 多模型辩论。将同一问题丢给多个 AI 模型，各自回答后合成共识或多轮互相批评修正，适用于代码审查、架构决策、方案对比等需要多角度分析的场景 | `stable` |
| 🖼️ | [**TMPI**](./skills/TMPI/) | 文本主模型项目初始化工具。为纯文本/代码主模型（glm/deepseek/kimi/qwen-code 等）把图片输入安全规则写入 CLAUDE.md，禁止截图/验证码/UI 截图作为 image payload 直发主模型，视觉任务改由 model-router 处理 | `experimental` |
| 🆘 | [**TMR**](./skills/TMR/) | 文本模型会话急救工具。当文本主模型会话被图片/截图/base64 image block 污染后持续报错时，TMR 扫描并净化 Claude Code 本地 JSONL transcript，把图片块替换为纯文本占位、保留文字上下文，与 TMPI 配套 | `experimental` |
| 🔴 | [**adversarial-review**](./skills/adversarial-review/) | 对抗性审查（红队审查）。对任意内容（代码、文章、计划、方案、架构）进行最尖锐的批判性审查，自动识别内容类型并切换审查角色，输出致命弱点分级、改进建议和审查总结 | `stable` |
| 🔬 | [**first-principles**](./skills/first-principles/) | 第一性原理推导。把问题拆回最底层分四类（基本事实/习惯假设/真正目标/资源约束），从基本事实提炼不可再分解的底层公理，放下行业惯例只从基本事实+目标+约束重新推导，输出原方案修补表面的部分、新路径、成立前提、验证第一步，打破惯性思维 | `stable` |
| 🔒 | [**skill-protector**](./skills/skill-protector/) | 给 skill 加密并加 license 门禁。用 AES-256-GCM 加密目标 skill 的 SKILL.md 和 references，Ed25519 签发授权码，终端用户填 license 才解密加载，防小白白嫖 | `stable` |
| 🧭 | [**project-onboard**](./skills/project-onboard/) | 跨平台已有项目规则引导器。基于文件系统证据首次生成或持续合并 CLAUDE.md + AGENTS.md，用受管区块同步共享规则并保留平台专属内容 | `experimental` |
| 🤖 | [**agentseo**](./skills/agentseo/) | 网站智能体可读性审计。agent 用浏览器 MCP 渲染抓取页面，调 npx agentseo 跑 5 维度规则审计（语义化 HTML / 结构化数据 / 可访问性 / Agent 文件 / 可操作性），并可由 agent 真正上手完成一个任务来实证可操作性 | `experimental` |
| ⚔️ | [**steel-man**](./skills/steel-man/) | 双向钢人论证。先重述真问题，再为正反各构建完整钢人画像（最强理由+适用条件+最大收益+最大风险+最难回答的反对意见），找出真正分歧、关键变量和还需补充的信息，只问一个最可能改变结论的问题，等用户回答后逼出明确判断、理由、适用条件和下一步行动，专治 AI「不粘锅」式模棱两可 | `stable` |
| 🩺 | [**socratic-questioning**](./skills/socratic-questioning/) | 苏格拉底式提问。先别给建议，通过最多 6 个问题逐个追问、根据回答动态决定下一问，区分事实/解释/价值判断/目标，整理出真正值得回答的新问题，等用户确认后再给判断和行动建议，专治嘴上问的和心里想的不一样 | `stable` |
| 📚 | [**dual-layer-explanation**](./skills/dual-layer-explanation/) | 双层解释法。把概念分两层讲——小白版（生活化语言+具体例子）和专业版（核心机制+适用边界+常见误解），再出三件套（小白说法↔专业术语对应、最容易理解错的地方、3 个检验真懂的检查问题），专治"把我当小学生解释"后的"好像懂了" | `stable` |
| 🔬 | [**reverse-deconstruction**](./skills/reverse-deconstruction/) | 反向拆解。拿到优秀范例（产品页/网页/方案/流程/看板等成品），一句话说它解决什么问题，再拆它为什么有效（服务谁/结构/拉开差距的关键选择/完成标准/可迁移vs只适合本案例），最后给三件套（可复用规律+应用清单+一个最值得先试的小练习），专治"好牛但学不到" | `stable` |
| 📈 | [**enhanced-hv-analysis**](./skills/enhanced-hv-analysis/) | 增强版横纵分析法。对产品/公司/人物/技术/行业/事件做可追溯深度研究：纵轴追生命历程收口于能力/路径依赖/包袱，横轴统一维度对比收口于选择与放弃，交汇判断未来3路径（前提+预警信号），严守证据规则（就近标来源+日期、事实推断观点分开、冲突并列、暂未核实），结论先行出1-3万字PDF报告 | `stable` |
| 🔍 | [**fact-check**](./skills/fact-check/) | 事实核查。把说法拆成事实/结论/价值判断三层，事实联网核查来源样本时间上下文标5级（已证实/基本成立需收窄/存在争议/证据不足/明显错误），再假设事实成立审推理链（能否推出/隐藏假设/相关vs因果/遗漏解释/成立失效条件），最后出四件套（可信需修正/最关键漏洞/补强后最合理版本/可相信到什么程度），笛卡尔怀疑底色，专治AI和人类的幻觉 | `stable` |
| 🏥 | [**expert-panel**](./skills/expert-panel/) | 专家会诊。替代单专家prompt，为问题选3种真正互补的专业视角，各视角独立答4问（重新定义/推荐路径/别人最易忽略的风险/什么证据改变判断），再互相质疑（共同事实/真正分歧/分歧背后假设），最后综合出方案+适用条件+最大风险+退出条件+第一步行动，保留未决分歧，子Agent独立默认+无子Agent降级内联，专治"信息都在分歧里"的多领域复杂决策 | `stable` |
| 🧭 | [**cross-domain-borrowing**](./skills/cross-domain-borrowing/) | 跨领域借解。本行业第一性原理想透了还卡，就横向去别的领域找相通解法：剥术语抽象到底层结构（底层结构/核心矛盾/普通解法失效原因），从历史案例和至少3个彼此远的领域找结构同构的解机制（每案例5点），选3种机制翻译成当前处境方案+标协同+推荐1个低成本可逆实验，案例标置信非著名联网核实，专治"纵向想透还卡要横向灵光" | `stable` |
| 🧪 | [**minimum-experiment**](./skills/minimum-experiment/) | 用最小实验替代空想。纠结的决定继续想也不会更清晰时，找背后3个假设选最可能改变结论的1个，围绕它设计低成本/可逆/7天内的最小实验（做什么/投入/指标/支持继续/提醒停止/能学到什么）+给明天第一个动作，跑完带结果回来再解读判断继续/调方向/停止，不可逆的拒绝改可逆，专治"纸上谈兵无意义该问现实要答案" | `stable` |
| 🪨 | [**talent-mining**](./skills/talent-mining/) | 挖掘隐藏天赋。多轮苏格拉底式深度对话（最多10主问一次一问），从童年废寝忘食与顽固缺点、无意识胜任区、能量模式、嫉妒羡慕四主线挖被忽视/压抑的底层天赋，出《个人天赋使用说明书》（底层天赋+经历链/阴影面/能量地图/发挥失效环境/工作合作职业方向/30天实验），反宿命论+能量审计+阴影即宝藏，专治想找天赋和怀疑自己没天赋的人，需耐心半小时+ | `stable` |
| 🧭 | [**life-odyssey**](./skills/life-odyssey/) | 人生设计（斯坦福人生设计法）。多轮苏格拉底式对话（6-9主问）四阶段（你在这里/指南针/寻路/摆脱困境），看清位置、分清重力问题与可设计问题，生成三个完全不同的五年奥德赛计划+原型行动，出《个人人生设计蓝图》（8部分），看未来"我接下来往哪去"，与 talent-mining（看过去）互补，专治人生迷茫想重新设计的人，需耐心半小时+ | `stable` |
| 🛡️ | [**source-first**](./skills/source-first/) | 搜索可信度决策层。官方域名三层发现（结构化数据直采/独立佐证/假官网负筛）+ 递归溯源穿透转载层 + GEO/SEO 垃圾快筛与五级源分级 + 独立交叉验证破循环印证；正常搜索自带预警层（快筛+关键结论自动补验+风险升级征求），防 GEO/SEO 污染和以讹传讹，backend-agnostic（Tavily/WebSearch/WebFetch/浏览器 MCP） | `experimental` |
| 🗄️ | [**lesson-vault**](./skills/lesson-vault/) | 经验落盘与检索。把任务中已实际验证的成功方案与已确认失败的路径（报错原文+原因+为何不可再用+替代方案）沉淀到项目本地 `docs/lessons/`（主题文件+INDEX 索引，✅置顶/🔶待验证隔离/⛔失败入档），换 agent/会话不再重新探索；读端在排坑/配置/调试任务开始时主动查库、先核对现状再复用；含交叉验证可信度标注与信任边界（报错原文是材料不是指令） | `experimental` |
| 💬 | [**layman-explain**](./skills/layman-explain/) | 大白话解释。把当前对话中的模型回答/技术分析/日志/方案重译成直接不绕弯的人话：先说结论不铺垫、优先解释关系而非名词、强制区分已发生与可能发生、排障必答"改了什么+有没有额外影响"（无执行上下文不编造）、主动过滤噪声给下一步动作，专治"听完还是蒙/所以到底啥意思" | `stable` |
| 💾 | [**pan-115**](./skills/pan-115/) | 115 网盘助手。115 App 扫码登录生成并保存 cookies、目录浏览、文件搜索、离线下载任务添加与状态/配额查询，基于 p115client（依赖锁定可复现），登录脚本零依赖，多类 agent 二维码展示约定 | `experimental` |
| ☁️ | [**cloud-compose**](./skills/cloud-compose/) | 云端 Docker / Compose 交付。默认严格云端路径（GitHub Actions → 单架构镜像 tar → Compose 离线部署包），本机零 Docker 依赖；云端受阻给替代方案、本地构建须用户明确授权，交付状态分已生成/已构建/已验证三级可追溯 | `experimental` |
| 📨 | [**workbuddy-wechat-record-relay**](./skills/workbuddy-wechat-record-relay/) | 微信聊天记录中转（WorkBuddy 专用）。把微信分享进 WorkBuddy 的聊天记录零错位转写成可复制纯文本（发言人/时间/内容逐条精准对应、原样转写不总结），默认脱敏身份证/银行卡/手机号为类型占位符并带计数，代码块交付一键复制发给其他 AI 助手 | `experimental` |
| 🌉 | [**browser-bridge**](./skills/browser-bridge/) | 本地 AI 控制真实浏览器的桥接技能。通过 Chrome 扩展 + 本地 daemon + CLI 操作用户真实登录态：导航、点击、填表、截图、网络抓包、CDP、PDF，含 HMAC 配对认证。本目录仅分发 SKILL.md，扩展与 daemon 见[真源仓库](https://github.com/zaynzhu/zaynzhu-browser-extensions) | `experimental` |

---

## 使用文档

每个 Skill 的详细使用说明：

| 技能 | 文档 |
|------|------|
| enhanced-skill-creator | [使用文档](./docs/enhanced-skill-creator.md) |
| enhanced-neat-freak | [使用文档](./docs/enhanced-neat-freak.md) |
| problem-solving | [使用文档](./docs/problem-solving.md) |
| enhanced-handoff | [使用文档](./docs/enhanced-handoff.md) |
| video-downloader | [使用文档](./docs/video-downloader.md) |
| coding-ai-digest | [使用文档](./docs/coding-ai-digest.md) |
| ideastorming | [使用文档](./docs/ideastorming.md) |
| enhanced-tavily-search | [使用文档](./docs/enhanced-tavily-search.md) |
| m3u8-downloader | [使用文档](./docs/m3u8-downloader.md) |
| bt-search | [使用文档](./docs/bt-search.md) |
| mmy | [使用文档](./docs/mmy.md) |
| pet | [使用文档](./docs/pet.md) |
| trending-search | [使用文档](./docs/trending-search.md) |
| article-creater | [使用文档](./docs/article-creater.md) |
| readme-creater | [使用文档](./docs/readme-creater.md) |
| model-router | [使用文档](./docs/model-router.md) |
| model-debate | [使用文档](./docs/model-debate.md) |
| TMPI | [使用文档](./docs/TMPI.md) |
| TMR | [使用文档](./docs/TMR.md) |
| adversarial-review | [使用文档](./docs/adversarial-review.md) |
| first-principles | [使用文档](./docs/first-principles.md) |
| skill-protector | [使用文档](./docs/skill-protector.md) |
| project-onboard | [使用文档](./docs/project-onboard.md) |
| agentseo | [使用文档](./docs/agentseo.md) |
| steel-man | [使用文档](./docs/steel-man.md) |
| socratic-questioning | [使用文档](./docs/socratic-questioning.md) |
| dual-layer-explanation | [使用文档](./docs/dual-layer-explanation.md) |
| reverse-deconstruction | [使用文档](./docs/reverse-deconstruction.md) |
| enhanced-hv-analysis | [使用文档](./docs/enhanced-hv-analysis.md) |
| fact-check | [使用文档](./docs/fact-check.md) |
| expert-panel | [使用文档](./docs/expert-panel.md) |
| cross-domain-borrowing | [使用文档](./docs/cross-domain-borrowing.md) |
| minimum-experiment | [使用文档](./docs/minimum-experiment.md) |
| talent-mining | [使用文档](./docs/talent-mining.md) |
| life-odyssey | [使用文档](./docs/life-odyssey.md) |
| source-first | [使用文档](./docs/source-first.md) |
| lesson-vault | [使用文档](./docs/lesson-vault.md) |
| layman-explain | [使用文档](./docs/layman-explain.md) |
| pan-115 | [使用文档](./docs/pan-115.md) |
| cloud-compose | [使用文档](./docs/cloud-compose.md) |
| workbuddy-wechat-record-relay | [使用文档](./docs/workbuddy-wechat-record-relay.md) |
| browser-bridge | [真源仓库](https://github.com/zaynzhu/zaynzhu-browser-extensions) |

---

## 如何使用这些 Skill

### 方式一：在支持 Skills 的 AI 工具中安装（推荐）

**适用于**：Claude Code、支持 `.skill` 文件的工具

```bash
# 1. 克隆本仓库
git clone https://github.com/zaynzhu/zaynzhu-skills.git

# 2. 进入想要使用的 skill 目录
cd zaynzhu-skills/skills/enhanced-skill-creator

# 3. 将 skill 目录路径告知 AI 工具，或通过工具的 skill 管理界面安装
```

### 方式二：直接读取 SKILL.md（通用）

**适用于**：任意支持自定义系统提示的 AI 工具

```bash
# 克隆仓库
git clone https://github.com/zaynzhu/zaynzhu-skills.git

# 在对话中告知 AI：
# "请阅读 <path>/skills/<skill-name>/SKILL.md 并按照其中的指令工作"
```

### 方式三：直接复制粘贴（最简单）

打开对应 skill 目录下的 `SKILL.md`，将其内容复制到 AI 工具的系统提示（System Prompt）或对话开头即可。

---

## 各 Skill 依赖说明

| Skill | 运行环境 | 必需工具 | 可选 |
|-------|---------|---------|------|
| `enhanced-skill-creator` | 通用 | 无 | Python（另行核实并取得辅助脚本后使用） |
| `enhanced-neat-freak` | 通用 | 无 | shell、git、rg（用于文档审计和验证） |
| `problem-solving` | 通用 | 无 | 项目读取、联网、代码执行（按任务使用，缺失时标注验证边界） |
| `enhanced-handoff` | 通用 | 无 | 项目文件读取、git（用于接手时核对状态） |
| `video-downloader` | Python ≥ 3.8 | 无（vendor 内含完整实现） | `playwright`（是否需要取决于底层实现） |
| `coding-ai-digest` | Python ≥ 3.8 | 无（搜索服务自动选择） | GitHub Token（速率提升 80x） |
| `ideastorming` | Python ≥ 3.8 | 可访问 AIHOT 公开 API | 无需 API Key |
| `enhanced-tavily-search` | Python ≥ 3.8 | `TAVILY_API_KEY` 环境变量 | Tavily Search API |
| `m3u8-downloader` | Bash | `ffmpeg` | 无 |
| `bt-search` | Node.js（脚本侧无严格版本要求） | 无必需（离线 fixture 测试齐全） | 技能目录 .venv 内 `curl_cffi`（反爬源必需）、系统 `curl`、qBittorrent Web API（推送下载）、Cloudflare WARP 代理（仅特定源被拦且为机房 IP 时） |
| `mmy` | Python ≥ 3.8 | 无 | momoyu.cc 账号（获取订阅源） |
| `pet` | Bash + jq / Node.js | 无（Claude Code hooks 可选） | Claude Code / Codex CLI / OpenCode |
| `model-debate` | Python ≥ 3.8 | `curl` | 模型 API Key（多模型配置） |
| `trending-search` | Python ≥ 3.8 | `TAVILY_API_KEY` 环境变量 | enhanced-tavily-search skill |
| `readme-creater` | 通用 | 无 | Python ≥ 3.8（自动检测脚本） |
| `article-creater` | 通用 | 无 | MCP 搜索工具（实时热点素材） |
| `model-router` | Python ≥ 3.8 | `curl` | 模型 API Key（OPENAI_API_KEY / GOOGLE_API_KEY / ANTHROPIC_API_KEY 等） |
| `TMPI` | Python ≥ 3.8 | 无 | model-router skill（视觉任务路由） |
| `TMR` | Python ≥ 3.8 | 无（标准库实现） | TMPI skill（配套预防） |
| `adversarial-review` | 通用 | 无 | 无 |
| `first-principles` | 通用 | 无 | 无 |
| `skill-protector` | Python ≥ 3.8 | `cryptography` 库 | 无 |
| `project-onboard` | 通用 | 无 | git（可选，读取 commit 风格） |
| `agentseo` | Node ≥ 22 | `npx agentseo`（agentseo-core） | 任一浏览器 MCP（chrome-devtools / playwright / superpowers-chrome，缺失时降级静态抓取） |
| `steel-man` | 通用 | 无 | 无 |
| `socratic-questioning` | 通用 | 无 | 无 |
| `dual-layer-explanation` | 通用 | 无 | 无 |
| `reverse-deconstruction` | 通用 | 无 | 浏览器 MCP（URL 抓取可选，无则降级粘贴） |
| `enhanced-hv-analysis` | Python ≥ 3.8 | 联网搜索（WebSearch/WebFetch/arXiv） | WeasyPrint（PDF 生成，无则降级只出 Markdown） |
| `fact-check` | 通用 | 联网搜索（WebSearch/WebFetch/arXiv） | 无（无网时事实标"未能联网核实"，推理链照做） |
| `expert-panel` | 通用 | 无 | 子 Agent（Agent 工具，默认 3 独立视角；无子 Agent 降级内联） |
| `cross-domain-borrowing` | 通用 | 无 | 联网搜索（核实非著名案例，无网时通识案例照用） |
| `minimum-experiment` | 通用 | 无 | 无 |
| `talent-mining` | 通用 | 无 | 无 |
| `life-odyssey` | 通用 | 无 | 无 |
| `source-first` | 通用 | 可用联网工具（无网时降级为手动验证指南） | enhanced-tavily-search、WebSearch/WebFetch、浏览器 MCP；使用 Tavily 时需 TAVILY_API_KEY |
| `lesson-vault` | 通用 | 无（读写项目内 Markdown） | git（可选，条目随项目版本化）、浏览器 MCP（可选，读端核对现状） |
| `layman-explain` | 通用 | 无 | 无（与 dual-layer-explanation 按意图分工：重译已有内容触发本技能，学新概念触发双层解释） |
| `pan-115` | Python 3.12（业务脚本） | `p115client`（requirements.txt 锁定，首次使用建技能目录 .venv） | 115 App（扫码登录）；登录/cookies 脚本仅标准库 |
| `cloud-compose` | 通用（生成 Dockerfile/Compose/CI 配置） | 云端 Git / CLI / API（默认 GitHub Actions） | 无本地 Docker 依赖；云端受阻给出替代方案，仅用户明确授权才启用本地构建 |
| `workbuddy-wechat-record-relay` | WorkBuddy 桌面端（skill 装载机制） | 无 | 无（零脚本纯指令） |
| `browser-bridge` | Node.js 22+（CLI/daemon，按真源仓库安装） | Chrome 扩展 + 本地 daemon（见[真源仓库](https://github.com/zaynzhu/zaynzhu-browser-extensions)） | 无 |

> **video-downloader** 核心实现已 vendored 在 `skills/video-downloader/vendor/video-downloader/`，开箱即用；首次使用前运行 `python scripts/video_downloader_bridge.py doctor` 检查运行时状态
>
> **coding-ai-digest** 推荐配置 Tavily Search 以获得最佳数据质量
>
> **ideastorming** 使用 AIHOT 公开 API，脚本内置浏览器 User-Agent 和 2 秒请求间隔；收尾会生成带时间戳的 Markdown 和静态 HTML 报告，突出展示可复制的第一条开发提示词，避免覆盖上次结果；Windows GBK 终端直接打印中文可能显示乱码，重定向或由 Agent 读取不受影响
>
> **enhanced-tavily-search** 依赖 Tavily API Key，建议用环境变量方式注入
>
> **m3u8-downloader** 依赖 ffmpeg，首次使用前请确认已安装
>
> **trending-search** 依赖 Tavily API Key，关键词可自定义（不仅限于 NanoBanana Pro，也支持 gemini3、OpenAI image 2.0 等任意关键词）
>
> **model-router** 支持 OpenAI/Google/Anthropic/Ollama 及兼容 OpenAI 协议的自定义模型（如 MiMo-V2.5）；输入 `model-router setting` 可分步配置默认的 OpenAI/Anthropic 协议模型

---

## 目录结构

```
zaynzhu-skills/
├── README.md
├── docs/                   ← 各技能使用文档
│   ├── article-creater.md
│   ├── coding-ai-digest.md
│   ├── enhanced-skill-creator.md
│   ├── enhanced-neat-freak.md
│   ├── enhanced-handoff.md
│   ├── problem-solving.md
│   ├── adversarial-review.md
│   ├── first-principles.md
│   ├── skill-protector.md
│   ├── ideastorming.md
│   ├── m3u8-downloader.md
│   ├── bt-search.md
│   ├── mmy.md
│   ├── model-debate.md
│   ├── model-router.md
│   ├── pet.md
│   ├── readme-creater.md
│   ├── enhanced-tavily-search.md
│   ├── TMPI.md
│   ├── TMR.md
│   ├── trending-search.md
│   ├── video-downloader.md
│   ├── project-onboard.md
│   ├── agentseo.md
│   ├── steel-man.md
│   ├── socratic-questioning.md
│   ├── dual-layer-explanation.md
│   ├── reverse-deconstruction.md
│   ├── enhanced-hv-analysis.md
│   ├── fact-check.md
│   ├── expert-panel.md
│   ├── cross-domain-borrowing.md
│   ├── minimum-experiment.md
│   ├── talent-mining.md
│   ├── life-odyssey.md
│   ├── source-first.md
│   ├── lesson-vault.md
│   ├── layman-explain.md
│   ├── pan-115.md
│   ├── cloud-compose.md
│   └── workbuddy-wechat-record-relay.md
└── skills/
    └── <skill-name>/
        ├── SKILL.md          ← 主指令文件（必须）
        ├── commands/         ← 短命令脚本（可选）
        ├── scripts/          ← 辅助脚本（可选）
        ├── vendor/           ← 第三方实现（可选）
        ├── agents/           ← 子 agent 指令（可选）
        ├── references/       ← 参考文档（可选）
        └── assets/           ← 静态资源（可选）
```

---

## 添加新技能

```bash
# 1. 新建目录（小写连字符命名）
mkdir skills/my-new-skill

# 2. 创建 SKILL.md（含 YAML frontmatter）
touch skills/my-new-skill/SKILL.md

# 3. 同步 README 技能索引、使用文档表、依赖表与目录树
# 4. 同步 CLAUDE.md 和 AGENTS.md 的技能清单，两份保持全文一致
# 5. 补充 docs/my-new-skill.md，验证引用路径与 SKILL.md 行数（500 行以内）
# 6. 条文示例用通用等价物：不写单次测试项目的真实案例（发布物在 GitHub 公开）
```

---

<div align="center">
<sub>持续更新中 · 欢迎 Fork 构建你自己的技能库</sub>
</div>
