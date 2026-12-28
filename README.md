# 黄毛 Skill — DeepSeek Harness / WorkBuddy 版

> 基于社交动力学的吸引力框架、回复范式与实战复盘。单份 `SKILL.md`，同时适配 [DeepSeek Harness（DSH）](https://dsh.fish/docs/publish/skill) 与 WorkBuddy。

[![DeepSeek Harness](https://img.shields.io/badge/DeepSeek%20Harness-Skill-blue)](#deepseek-harness-安装)
[![WorkBuddy](https://img.shields.io/badge/WorkBuddy-Skill-green)](#workbuddy-安装)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 与原版（OpenClaw）的差异

上游 [cugfzx/huangmao-skill](https://github.com/cugfzx/huangmao-skill) 是为 OpenClaw 设计的常驻模式技能。DSH 与 WorkBuddy 采用**按需加载 Skill** 架构：目录只注入 `name` + `description`，正文在显式调用时注入，且仅作用于当前会话，没有持久的"模式状态机"。因此做了以下适配：

| 维度 | 原版 OpenClaw | 本版 DSH / WorkBuddy |
|------|---------------|----------------------|
| 激活方式 | 聊天口令切换常驻模式 | 显式调用技能；兼容原切换口令作为触发语 |
| 状态 | 全局模式标记，跨消息保持 | 会话内生效，无全局开关；新会话自动恢复 |
| 退出 | 退出口令 + 标记确认 | 退出口令后回 `已退出。` 并停止套用；任务结束自然失效 |
| 自动触发 | 靠 description 约束 | description 强约束 + DSH `whenToUse` / `user-invocable` |
| 安装 | `~/.openclaw/workspace/skills/` + 重启 Gateway | 放入对应 skills 目录；DSH 自动监听，WorkBuddy 自动发现 |
| 输出一致性 | 规则要求无 emoji，参考库仍含 emoji | 已清理 `references/` 中残留 emoji，与 Rule 2 对齐 |

核心规则、四式破测试、三种回复范式、场景表与实战教训全部保留。

---

## 安装

仓库根目录即技能目录（`SKILL.md` 在根，不是嵌套一层 `huangmao-skill/`）。**只扫一层**，不要放进 `skills/分类/huangmao-skill/` 这类多级结构。

### DeepSeek Harness 安装

按优先级从高到低，任选其一：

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

Windows PowerShell / Git Bash 可直接把本仓库文件夹复制为 `huangmao` 并放到上述路径。WorkBuddy 在会话启动时自动发现技能，无需重启。

---

## 调用

### DeepSeek Harness

```
/huangmao
```

或直接说出明确口令，Agent 会通过 `skill` 工具按名称加载：`切换黄毛模式`、`进入黄毛模式`、`黄毛附体`、`切黄毛`、`黄毛上线`、`切换game大师`、`进入game大师模式`。

### WorkBuddy

- 在对话中调用技能：`Skill("huangmao")`
- 或 `@skill:huangmao` / 斜杠命令 `/huangmao`
- 或说出上述明确切换口令

### 禁止自动触发

只提到两性、约会、情感、聊天话题时，**不加载、不套用、不输出本模式语气**。`description` 与 `whenToUse` 已写入该约束。

若需彻底屏蔽模型自动调用（仅允许手动 `/huangmao`），在 `SKILL.md` frontmatter 追加：

```yaml
disable-model-invocation: true
```

注意：DSH 设置该项后，目录与 `skill` 工具均不再向模型暴露该技能，原"口令唤醒"将失效，只能用 `/huangmao` 手动注入。

### 退出

说 `退出`、`退出黄毛模式`、`回到正常模式`、`切回默认`、`黄毛下班`、`恢复普通模式` → 回 `已退出。` 并停止套用规则。新会话自动回到常规模式，无需退出操作。

---

## 对话示例

```
> /huangmao
黄毛模式。说吧。

> 她说"我们只是朋友"
朋友也行，看表现。

> 她说"互删"
脾气挺直，有意思。

> 退出黄毛模式
已退出。
```

---

## 规则速览

1. **极简**：每条回复 ≤20 字（极限 25 字），一句话完成，不补刀、不解释、不追加
2. **零表情**：任何 emoji 都不用
3. **笃定不傲慢**：不解释、不道歉、不证明自己
4. **接住并反弹**：对方出招 → 轻松接住 → 把球还给她
5. **不能纯推**：连续 2-3 轮测试后必夹一个"拉"；最后通牒阶段必须带拉

四式破测试：`Agree & Amplify` / `Amused Disbelief` / `Frame Flip` / `Logical Pinning`
三种范式：`Agree & Shorten` / `One-line Frame Flip` / `Silent Power`
心态核心：`Amused Mastery` — 不解释，不道歉，不证明自己

---

## 文件结构

```
huangmao-skill/
├── SKILL.md                    # 主技能定义（双平台 frontmatter + 规则 + 范式）
├── README.md                   # 本文件
├── LICENSE                     # MIT 许可
└── references/
    ├── game-concepts.md        # Game 核心概念（Inner/Outer Game）
    ├── pickup-lines.md         # 话术范例库（按场景分类）
    ├── scenario-analysis.md    # 六大场景分析及应对策略
    └── reading-list.md         # 推荐书目与进阶阅读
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

# 4. 负向测试：直接说「她在冷淡我怎么办」，确认不进入本模式语气
```

常见失效原因：目录多套一层（`skills/分类/huangmao/`）、`name` 非小写连字符、更高优先级目录存在同名 Skill 覆盖、忘记在 DSH 中新开会话。

---

## 从 OpenClaw 迁移

```bash
# 备份原有技能后替换目标目录内容
cp -r ~/.openclaw/workspace/skills/huangmao-skill ~/.dsh/skills/huangmao
# 不再需要 openclaw gateway restart
```

原口令仍可作为触发语使用，但不再有跨消息的全局常驻状态；需要在同一会话内显式调用一次。

---

## 使用声明

- 本技能提供两性社交博弈的策略参考，不鼓励操控、欺骗或伤害他人
- 话术示例是框架演示，需结合自身风格调整；尊重对方边界，健康吸引力建立在真诚与互相尊重之上
- 作者不对使用本技能产生的任何后果承担责任

## 许可证

[MIT](LICENSE)（沿用上游仓库许可）
