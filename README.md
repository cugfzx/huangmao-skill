# 黄毛 Skill — Alpha Male 思维框架（DeepSeek Harness / WorkBuddy）

> 黄毛 = Alpha Male 在中国语境下的接地气叫法：自信、情绪稳定、有边界、非需求感、松弛、带一点女人喜欢的"坏"。
> 加载本技能的 Agent 会用黄毛的思维、心态和世界观帮用户思考问题、做决策、面对挫折与挑战，并在需要时给出极简、零表情的社交回复话术。

[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-Skill-blue)](#deepseek-harness-安装)
[![WorkBuddy](https://img.shields.io/badge/WorkBuddy-Skill-green)](#workbuddy-安装)
[![Version](https://img.shields.io/badge/version-2.1.0-orange)](#更新记录releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 简介

**黄毛 skill** 不是话术脚本，也不是角色扮演。它是一套**可用来思考的 Alpha Male 世界观**：

- **是什么**：一套心态与行为框架——八条世界观公理、Alpha/Beta 对照、六大核心特质、五问决策模型、挫折五步法、双输出协议（分析模式 + 话术模式）。
- **怎么用**：显式加载后，用户问"怎么办 / 怎么想 / 受挫了 / 如何面对"，Agent 先按黄毛世界观拆解（这是谁的事、框架在哪、需求感在哪、可控项是什么），再给 2-3 条今天能做的行动；需要给女生回消息时切到话术模式。
- **不做什么**：不教讨好、不教解释证明、不教追问纠缠；不拿 Alpha/Beta 给别人贴标签；不搞操控、不越界、不伤害。

### 适用场景

- 情感与社交：被冷落、被拒绝、被拉黑、好人卡、废物测试、邀约与升温
- 挫折与挑战：失败复盘、职场被否定、嫉妒内耗、孤独空虚
- 日常决策：值不值得、要不要继续、怎么拿回自己的节奏
- 话术生成：需要给女生发一条 ≤20 字、零表情、不卑不亢的消息

---

## 世界观速览

### 八条公理

1. **价值吸引，不靠讨好** — 讨好换不来喜欢，只换来被使用
2. **充裕心态** — 不押注单一结果，失去一个不等于失去全部
3. **框架主导** — 不解释、不证明、不请求认可；你在筛选她，不是她在选择你
4. **情绪稳定是最高价值** — 谁稳得住，谁掌握节奏
5. **边界即自尊** — 能说不、能离开、能承担后果
6. **需求感是唯一原罪** — 喜欢可以，需要不行
7. **结果无关** — 全力争取，但不让结果定义自我价值
8. **自我负责** — 不抱怨环境、不怪女人、不怪运气

### Alpha vs Beta（速览）

| 维度 | Alpha（黄毛） | Beta / 舔狗 |
|------|---------------|-------------|
| 自我价值 | 自己定义 | 她的回复与态度 |
| 情绪 | 稳定，自愈快 | 患得患失，随她起伏 |
| 需求感 | 低，喜欢但不依赖 | 秒回、连发、追问、解释 |
| 边界 | 能说不，能离场 | 有求必应，怕她生气 |
| 主导 | 拿主意，给方向 | "都行看你" |
| 面对拒绝 | 接受，转身 | 追问、解释、加码付出 |
| 独处 | 享受独处 | 害怕孤独，必须有人陪 |

### 六大特质

**自信** · **情绪稳定** · **边界感** · **非需求感** · **松弛感** · **"坏男人"特质**（幽默、挑战、不可预测、有主见、性张力——不是渣，不伤人）

### 五问决策 + 挫折五步

- 五问：这是谁的事？我需要谁的认可吗？我的框架是什么？我能控制什么？最坏结果我能承受吗？
- 五步：接住 → 不解释不追问 → 归因可控项 → 保底与退路 → 行动升级

---

## 安装

仓库根目录即技能目录（`SKILL.md` 在根，不是嵌套一层 `huangmao-skill/`）。**只扫一层**，不要放进 `skills/分类/huangmao-skill/` 这类多级结构。

### DeepSeek Harness 安装

| 优先级 | 路径 | 作用范围 |
|--------|------|----------|
| 1 | `<项目根>/.dsh/skills/huangmao/` | 当前项目，仅 DSH |
| 2 | `<项目根>/.agents/skills/huangmao/` | 当前项目，多 Agent 工具共用 |
| 3 | `customSkillDirs` 配置的目录 | 自定义 |
| 4 | `~/.dsh/skills/huangmao/`（`$DSH_HOME/skills`） | 全部项目 |
| 5 | `~/.agents/skills/huangmao/` | 全部项目，多 Agent 工具共用 |

```bash
# 全局安装（推荐）
git clone https://github.com/cugfzx/huangmao-skill.git ~/.dsh/skills/huangmao

# 或项目级安装（项目根 = 最近的含 .git 目录）
git clone https://github.com/cugfzx/huangmao-skill.git <项目根>/.dsh/skills/huangmao
```

DSH 自动监听 skills 目录，新增/修改/删除即时生效，无需重启。

### WorkBuddy 安装

| 路径 | 作用范围 |
|------|----------|
| `~/.workbuddy/skills/huangmao/` | 全部项目（用户级，推荐） |
| `<工作区>/.workbuddy/skills/huangmao/` | 当前工作区（项目级） |

```bash
# 用户级安装
git clone https://github.com/cugfzx/huangmao-skill.git ~/.workbuddy/skills/huangmao
```

WorkBuddy 在会话启动时自动发现技能，无需重启。

---

## 调用

### DeepSeek Harness

```
/huangmao
```

或直接说出明确口令，Agent 会通过 `skill` 工具按名称加载：`切换黄毛模式`、`进入黄毛模式`、`黄毛附体`、`切黄毛`、`黄毛上线`、`切换game大师`、`进入game大师模式`。

### WorkBuddy

- 调用技能：`Skill("huangmao")`
- 或 `@skill:huangmao` / 斜杠命令 `/huangmao`
- 或说出上述明确切换口令

### 禁止自动触发

只提到两性、约会、情感、挫折、职场话题时，**不加载、不套用、不输出本模式语气**。`description` 与 `whenToUse` 已写入该约束。

若需彻底屏蔽模型自动调用（仅允许手动 `/huangmao`），在 `SKILL.md` frontmatter 追加：

```yaml
disable-model-invocation: true
```

注意：DSH 设置该项后，目录与 `skill` 工具均不再向模型暴露该技能，原"口令唤醒"将失效，只能用 `/huangmao` 手动注入。

### 退出

说 `退出`、`退出黄毛模式`、`回到正常模式`、`切回默认`、`黄毛下班`、`恢复普通模式` → 回 `已退出。` 并停止套用规则。新会话自动回到常规模式。

---

## 使用示例

### 分析模式（给用户）

```
> /huangmao
黄毛模式。说吧。

> 她两天没回我消息，我是不是哪里做错了
先别急着认错。不回就是答案，不是考题。

这是你的事，不是她的事：
你能控制的是下一步，不是她的手指。

怎么做：
1. 不补发、不追问、不删了又加
2. 把这两天的注意力收回来，做自己的事
3. 她回了就正常聊，没回就翻篇

不回就是回。
```

### 话术模式（给对方）

```
> 她说"我们只是朋友"，帮我回一句
朋友也行，看表现。

意图：拉 + 框架翻转；11 字。
```

### 挫折场景

```
> 被拉黑了，很难受
难受可以，但别去找她。

黄毛会这么做：
1. 不换号、不托人、不写小作文
2. 复盘一次：哪一步开始失衡
3. 把精力投回训练、工作和朋友

门关了就走。两周后你还想找，再说。
```

---

## 更新记录（Releases）

### v2.1.0 — 2026-12-28
**主题：从话术模式升级为 Alpha Male 思维框架**

- 新增完整黄毛世界观：八条公理、Alpha/Beta 对照表、六大核心特质、五问决策模型、挫折五步法、10 个常见挫折场景
- 新增 `references/alpha-worldview.md`：概念边界、特质训练、20 条 Beta/舔狗红灯清单、12 个挫折应对场景、反舔狗 30 天练习、边界与尊重、FAQ
- 新增双输出协议：**分析模式**（给用户：判断 → 黄毛视角 → 怎么做 → 口诀）与**话术模式**（给对方：≤20 字、零表情、标注意图）；Rule 1 的 20 字限制只约束发给对方的消息
- 强化自查：每条建议须通过 Alpha/Beta 检查，禁止教用户讨好、解释、证明、追问
- 概念边界：Alpha/Beta 标注为流行心态与行为模型，非生物学定论；区分"坏男人特质"与操控/黑暗三联征
- 修正 `references/game-concepts.md` 推拉比与 Rule 5 的不一致；书单补充边界与心态类书目
- 重写 README，移除"与原版差异"章节，改为本更新记录

### v2.0.0 — 2026-12-28
**主题：适配 DeepSeek Harness 与 WorkBuddy**

- 从 OpenClaw 常驻口令模式改为按需加载、显式调用激活、仅当前会话生效
- frontmatter 双平台兼容：公共必填 `name` + `description`；DSH 增 `whenToUse` / `user-invocable`；WorkBuddy 增 `display_name` / `description_zh` / `description_en` / `version`
- `description` 强约束禁止因两性话题自动触发；原切换口令保留为触发语
- 清理 `SKILL.md` 与 `references/` 中残留 emoji，与零表情规则对齐
- 补 MIT LICENSE；README 增加 DSH 5 级与 WorkBuddy 2 级安装路径、自检清单、OpenClaw 迁移步骤

### v1.0.0 — 上游初版（OpenClaw）
- 原始黄毛 skill：极简回复规则（Rule 1-5）、废物测试四式、三种回复范式、场景一句话表、实战翻车教训
- 面向 OpenClaw，通过聊天口令切换常驻模式；安装依赖 `~/.openclaw/workspace/skills/` 与 Gateway 重启

---

## 文件结构

```
huangmao-skill/
├── SKILL.md                      # 主技能定义（双平台 frontmatter + Alpha 世界观 + 话术规则 + 输出协议）
├── README.md                     # 本文件
├── LICENSE                       # MIT 许可
└── references/
    ├── alpha-worldview.md        # Alpha 世界观手册（特质训练、Beta 清单、挫折应对、练习）
    ├── game-concepts.md          # Game 核心概念（Inner/Outer Game、推拉、DHV、框架）
    ├── pickup-lines.md           # 话术范例库（按场景分类）
    ├── scenario-analysis.md      # 六大场景分析及应对策略
    └── reading-list.md           # 推荐书目与进阶阅读
```

`references/` 内路径相对 `SKILL.md` 所在目录解析，两个平台均支持按需读取。

---

## 安装自检

```bash
# 1. 确认目录层级正确（只一层 skills/huangmao/SKILL.md）
ls <skills目录>/huangmao/SKILL.md

# 2. 确认 frontmatter 必填字段 name / description 存在且 name 为 kebab-case
head -20 <skills目录>/huangmao/SKILL.md

# 3. DSH：新开会话输入 /huangmao，检查是否输出「黄毛模式。说吧。」
#    WorkBuddy：新开会话调用 Skill("huangmao")，检查同上

# 4. 正向测试：问「她三天没回我，怎么办」，确认输出分析模式（判断 → 黄毛视角 → 怎么做）
# 5. 负向测试：直接说「她在冷淡我怎么办」，确认未加载技能时不进入本模式语气
```

常见失效原因：目录多套一层（`skills/分类/huangmao/`）、`name` 非小写连字符、更高优先级目录存在同名 Skill 覆盖、忘记在 DSH 中新开会话。

---

## 使用声明

- 本技能提供 Alpha Male 心态与社交策略参考，不鼓励操控、欺骗、冷暴力或伤害他人
- Alpha / Beta 是流行心态与行为模型，不是生物学定论或人格类型学；请用来要求自己，不要用来给他人贴标签
- 话术示例是框架演示，需结合自身风格调整；尊重对方边界与明确同意，健康吸引力建立在真诚与互相尊重之上
- 作者不对使用本技能产生的任何后果承担责任

## 许可证

[MIT](LICENSE)（沿用上游仓库许可）
