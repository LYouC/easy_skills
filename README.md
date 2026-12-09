# Easy Skills

一套我日常使用的 AI 编码技能（Skills）集合。这里汇集了从优秀项目（matt poco）中学习、并结合自身实践打磨出来的技能，用于在 AI 编码工作流中复用稳定的做事方法。

## 目录结构

每个技能是一个独立文件夹，遵循 OpenCode Skill 规范：

```
easy_skills/
└── <skill-name>/
    ├── SKILL.md          # 技能主体：frontmatter(name/description) + 正文
    ├── agents/
    │   └── openai.yaml   # 可选：显示名与简介
    └── references/ assets/   # 可选：技能自带的补充文档与模板（如 project-init）
```

## 技能列表

| 技能 | 说明 |
| --- | --- |
| [`dev-wrap-up`](./dev-wrap-up/SKILL.md) | 开发收尾：开发结束后依次完成复盘、文档同步、提交。复盘总结「需求背景 / 实现方法 / 涉及模块 / 验证情况 / 风险遗留」；检查文档与实现是否一致并修正；按规范生成中文提交信息。支持显式触发与主动提醒。 |
| [`requirement-analysis`](./requirement-analysis/SKILL.md) | 需求分析（交互式）：先理解并确认需求，再补全缺口、边界、遗漏点与需要拍板的决策点；提问每轮 1–5 个，需决策处用选择题；按项目现状决定是否读相关代码；对话即需求说明，不产出正式文档；仅手动触发。 |
| [`project-init`](./project-init/SKILL.md) | 项目初始化（引导式）：动手前先把「目标 → 架构 → 文档 → 骨架」一次性对齐。先判定信息是否完备，不完备就带推荐答案追问；再复述理解、输出待审核的项目骨架与技术架构；确认后落地 `AGENTS.md` / `ARCHITECTURE.md` / `PLAN.md` / `PROGRESS.md` 与各模块 README 的文档体系（含独立的技术架构文档，架构 / 框架变化时须同步）。纯指令、无脚本，仅显式触发。 |

## 使用方式

- **项目内使用**：将这些技能文件夹放入项目的技能目录，或按 OpenCode 的 Skill 加载规则放置。
- **全局使用**：把技能文件夹复制到 `~/.config/opencode/skills/` 下即可被全局加载。
- **互相引用**：技能可被其他技能按名字直接引用（例如「开发完成后调用 `dev-wrap-up`」）。

## 新增技能约定

1. 一个技能一个文件夹，文件夹名即技能 `name`（英文 slug）。
2. `SKILL.md` 顶部使用 YAML frontmatter，包含 `name` 与 `description`；`description` 写清触发条件。
3. 正文保持可执行：说明「何时触发 / 做什么 / 判断规则 / 边界与安全」。
4. 可选的 `agents/openai.yaml` 提供显示名与简介。
