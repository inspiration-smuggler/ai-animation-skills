# AI 动画创作技能（ai-animation-skills）

中式美学动画模板与无厘头动物动画短剧全流程，融合为一个 skill：一条线让角色穿越剪纸、壁画、水墨、青花瓷、刺绣等传统工艺载体出美学爽感，一条线用单机关三段变奏做无对白动物搞笑短剧。两条线共用同一套生产纪律——身份锚点逐字锁定、先结构化文件后生成、先关键帧后视频、分段生成、逐帧质检、单段返修。

## 能干什么

- **中式美学动画**：场景穿越型 / 载体变身型两种打法，四槽位系统（身份锚点、触发道具、载体链、仪式高潮），12 种工艺载体库（宣纸水墨、青花瓷、苏绣、剪纸、皮影、年画、敦煌壁画、景泰蓝、漆器描金、绢本工笔、砖雕石刻、花灯彩扎），完整关键帧生图模板（母版 + 分载体变体 + 负面词），十二生肖系列化打法。
- **无厘头动物短剧**：无对白、只用拟声与动作音；双层冲突引擎（搭档内层出解法、对手外层出压力、对手抄作业镜像反超），五条升级公式，密度/节奏参数写死，系列锁定 + 单集结构化文件模板，双轨关键帧（起始帧 + 高光帧），视频提示词拼装顺序与补拍清单；含 3–4 分钟长篇连载层。
- **通用生产管线**：结构化文件 → 关键帧验收 → 小样试戏 → 分段图生视频 → 尾帧衔接拼接 → 文字/声音后期 → 逐帧质检与单段返修。

## 模块表

| 模块 | 内容 | 适合 |
|---|---|---|
| 共同原则 | 锚点锁定、文件先行、关键帧优先、小样试戏、不硬切、文字声音后期、逐帧质检、失败复盘结构 | 两条线通用 |
| 模块一：中式美学动画 | 两种打法、四槽位、12 载体库、生图模板、分段生成、质检、生肖系列化 | 生肖/节庆/品牌纪念、纯美学展示 |
| 模块二：无厘头动物短剧 | 总原则、系列锁定、故事引擎、单集结构化文件、双轨帧、生成锁定、检查补拍、长篇连载层 | 无对白动物搞笑、连载追更 |

## 目录结构

```
ai-animation-skills/
├── SKILL.md        # 融合版技能本体（共同原则 + 两个模块 + 使用流程）
├── README.md
├── LICENSE         # CC BY-NC 4.0
└── references/
    ├── chinese-aesthetic-yangnian-example.md    # 羊年六段全流程示例
    ├── nonsense-animal-series-template.md        # 系列锁定文件模板
    ├── nonsense-animal-episode-template.md       # 单集结构化文件模板
    └── nonsense-animal-longform-series-notes.md  # 长篇连载层笔记
```

## 安装方法

克隆本仓库后，把 `SKILL.md` 及 `references/` 一起放进你的技能目录（保持相对结构不变，SKILL.md 内以 `references/…` 引用模板与示例）：

```bash
git clone <本仓库地址> ai-animation-skills
# 将 SKILL.md 与 references/ 复制到你的 agent 技能目录，例如：
cp -r ai-animation-skills/SKILL.md ai-animation-skills/references <你的技能目录>/ai-animation-skills/
```

也可以不装技能、直接当手册用：按 SKILL.md 的「使用流程」选线，复制 references 里的模板填表，再把填好的四槽表/结构化文件与分段提示词逐段喂给生图、生视频模型。

## 说明

- 方法只借结构思想，不含任何原片画面、文案与他人角色/桥段；传统工艺元素为公有文化符号，角色形象请使用自有或通用形象，发布时标注 AI 生成。
- 生成走外部生图/生视频模型，本技能负责结构、提示词与审核流程。

## 许可

本仓库采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)（知识共享 署名-非商业性使用 4.0 国际）许可，全文见 [LICENSE](LICENSE)。

- **可以**：下载、学习、个人使用；二次修改后署名分享（须注明作者 inspiration-smuggler 及原仓库链接，并说明所做修改）。
- **不可以商用**：不得将本仓库内容用于商业目的，包括但不限于付费上架、打包售卖、作为商业产品/服务的组成部分或为其引流获利。商用须事先取得作者书面授权。
- 个别方法论源自公开项目再原创重写，文内已标注来源与授权边界，请保留标注。

Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may download, study, use it for personal purposes, and share adaptations with attribution. **Commercial use is prohibited** — including paid listing, resale, or use in commercial products/services — without prior written permission from the author.

### 附加条款 / Additional Terms

以下条款是对 CC BY-NC 4.0 许可的补充说明，用于明确「非商业性使用」的范围与署名方式；如与许可正文有冲突，以许可正文为准。

1. **商用定义从宽**：任何直接或间接以营利为目的的使用均属商用、为本许可所禁止，包括但不限于：付费上架技能市场、打包或拆分售卖、作为付费产品/课程/服务的一部分、通过 SaaS 或托管服务调用、企业或组织内部用于商业项目、以及免费分发但靠广告/带货/返佣等方式引流变现。
2. **禁止换皮**：改名、翻译、改写、摘取部分内容后再分发，仍受本许可约束，不得以此绕过非商业限制。
3. **署名要求**：分享或改编须保留作者名 inspiration-smuggler 与原仓库链接 https://github.com/inspiration-smuggler/ai-animation-skills ，标明所做改动，且不得暗示作者为其背书。
4. **权利保留**：作者保留全部权利，可自行商用本仓库内容并另行授权他人；本许可不授予任何商标权。
5. **商用授权**：商用须事先取得作者书面授权，请通过本仓库的 GitHub Issue 联系。
6. **违规终止**：违反本许可或上述条款，许可自动终止。
7. **免责**：本仓库内容按现状提供，不作任何明示或默示担保。

The following terms supplement the CC BY-NC 4.0 license by clarifying the scope of "NonCommercial" use and the manner of attribution; in case of conflict, the license text prevails.

1. **Broad definition of commercial use**: Any use directly or indirectly for commercial advantage or monetary compensation is prohibited, including but not limited to: paid listing on skill marketplaces, selling the work in whole or in part, incorporating it into paid products/courses/services, invoking it via SaaS or hosted services, internal use by a company or organization for commercial projects, and free distribution monetized through advertising, affiliate sales, or commissions.
2. **No circumvention by rebranding**: Renaming, translating, rewriting, or excerpting parts of the work for redistribution remains subject to this license and may not be used to evade the NonCommercial restriction.
3. **Attribution**: Sharing or adapting must credit the author inspiration-smuggler with a link to https://github.com/inspiration-smuggler/ai-animation-skills , indicate changes made, and must not imply endorsement by the author.
4. **Rights reserved**: The author reserves all rights, including commercial use and separate licensing; no trademark rights are granted.
5. **Commercial licensing**: Commercial use requires prior written permission from the author; contact via a GitHub Issue in this repository.
6. **Termination**: Violation of the license or these terms automatically terminates your rights.
7. **Disclaimer**: The work is provided "as is", without warranty of any kind.

## 更新日志

- **2026-12-27**：许可变更 MIT → CC BY-NC 4.0（可下载使用、署名分享，禁止商用，商用须作者书面授权）。

作者：inspiration-smuggler
