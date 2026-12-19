# blame-me · 中文方案评审 Skill

**中文方案评审 · Design review skill**

Windows 在仓库根目录运行 [`tools/start.cmd`](tools/start.cmd)，用默认编辑器打开说明。

从 [`SKILL.md`](SKILL.md) 开始。检查技能说明，用一个需求确认每轮只追问一个关键决策。 [协作与版本规范](AGENTS.md)

把产品需求、技术架构或项目计划交给模型，每轮讨论一个影响落地的决策。适合在开工前梳理取舍、约束和待验证的假设。本项目改编自 `grill-me`。

## 一键安装

先安装带有 npm 的 Node.js，然后在项目目录中打开终端，运行以下命令并按提示选择客户端：

```sh
npx skills add KBber/Blame-me
```

如果使用 Claude Code，可以直接安装到当前项目并跳过交互确认：

```sh
npx --yes skills add KBber/Blame-me --agent claude-code --yes
```

## 中文客户端安装

先安装 Git，在客户端打开的项目根目录运行对应的一行命令。Windows PowerShell、macOS 和 Linux 终端均可使用。每条命令只安装到当前项目。首次安装后重新打开该项目的会话，发送「用 blame-me 帮我挑刺：……」。

### DSH（DeepSeek Harness）

```sh
git clone --depth 1 https://github.com/KBber/Blame-me.git .dsh/skills/blame-me
```

### WorkBuddy

```sh
git clone --depth 1 https://github.com/KBber/Blame-me.git .workbuddy/skills/blame-me
```

### MiniMax Code（MCode）

```sh
git clone --depth 1 https://github.com/KBber/Blame-me.git .minimax/skills/blame-me
```

### ZCode

```sh
git clone --depth 1 https://github.com/KBber/Blame-me.git .zcode/skills/blame-me
```

MiniMax Code 可输入 `/skills blame-me` 检查，ZCode 可在输入框键入 `$` 后查找。参见 [MiniMax Code 技能说明](https://github.com/MiniMax-AI/minimax-code/blob/main/docs/tui-capabilities.md)和 [ZCode 中文文档](https://zcode.z.ai/cn/docs/skill)。

### 豆包工作

[下载 blame-me 技能包](https://raw.githubusercontent.com/KBber/Blame-me/main/downloads/blame-me.zip)，在豆包工作桌面端依次选择「插件·技能·工作台 → 技能 → 添加 → 上传技能」，选择 ZIP 文件，再在已安装技能中查找 `blame-me`。目前未核实可直接完成安装的官方终端命令。参见[使用同一上传入口的接入示例](https://www.bodoudou.com/connect)。


## 快速开始

如需手动安装，将整个 `blame-me` 文件夹复制到客户端的 skills 目录。例如，Claude Code 的个人安装路径为 `~/.claude/skills/blame-me/SKILL.md`。在普通聊天窗口中，也可以打开 [SKILL.md](./SKILL.md)，复制文件开头两行 `---` 分隔符之间的元数据之后的正文，作为新对话的第一条消息。

然后发送你的计划，例如：

> 帮我挑刺。我打算让两位客服用一个月试行工单自动分派，希望缩短首次响应时间。

模型会从一个具体取舍问起，例如试点优先覆盖哪类工单。你可以回复选项字母，也可以直接说明自己的约束。支持交互式提问的环境可使用选项面板，普通聊天窗口使用文字选项。

## 评审结果

讨论结束后，模型会整理《方案决策共识清单》，记录目标、范围、已选方案、选择理由，以及仍需验证的风险和下一步行动。


