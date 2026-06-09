# IdeaForge

IdeaForge 是一个 OpenClaw / Agent skill：把用户脑子里的模糊想法，推进成可执行、可交给另一个 agent 或开发者直接接手的项目方案文档。

它适合这些场景：

- “我想做个工具 / 小产品 / 页面 / 功能，但还没想清楚”
- vibe coding 前的需求澄清和方案设计
- 从想法到 PRD / PROJECT.md / 执行拆解
- 帮用户在多种实现路径里做取舍，而不是只列选项

## 能力概览

IdeaForge 会按以下流程工作：

1. 理解想法：复述核心意图，补齐关键上下文
2. 可行性分析：判断技术、素材、数据、时间和硬卡点
3. 拆解模块：把项目拆成可实现的独立模块
4. 逐个模块选方案：给出 2-3 个路径，并明确推荐
5. 输出文档：整理成另一个 agent / 开发者可直接接手的 `PROJECT.md`

## 安装方式

把本仓库放到 OpenClaw 的 skills 目录下，例如：

```bash
git clone https://github.com/BBBPPT/ideaforge.git ~/.openclaw/workspace/skills/ideaforge
```

或手动复制 `SKILL.md` 到：

```text
~/.openclaw/workspace/skills/ideaforge/SKILL.md
```

## 触发方式

当用户表达类似需求时使用：

- 我想做个 xxx
- 帮我做个工具
- 有个 idea
- vibe coding 前先帮我想清楚
- 想做一个产品 / 页面 / 功能，但还没定方案

## 核心原则

- 替用户想，不要等用户想
- 方案有分支，推荐有理由
- 用户选了一个方向后，主动追问/指出衍生问题
- 最终文档必须能让另一个 agent 零歧义接手
- 遇到技术难点时主动补参考资料，而不是空口设计

## 文件

- `SKILL.md`：skill 主体说明
- `README.md`：仓库说明
- `LICENSE`：MIT License

## License

MIT
