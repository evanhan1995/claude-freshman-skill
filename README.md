# Freshman — 新手友好的 Claude Code 项目工作流

一条 `/freshman new` 从模糊想法走到交付文档，一条 `/freshman fix` 从 bug 报告走到修复验证。7 个 station 自动推进，关键门禁等你确认，全程零配置。

## 两条链

```
新功能: idea-refine → grill-me → spec → prototype → incremental-impl → review → handoff
修 bug: diagnose → incremental-impl → review
```

- **自动推进**的 station 静默过渡，一句 "→ next" 带过
- **等待确认**的 gate 输出摘要，你选继续/调整/跳过
- 从 prototype 开始自动启用 caveman 极简通信模式，砍 ~75% 废话
- 随时可喊：暂停 / 跳过 / 重来

## 安装

```bash
# 进入 skills 目录
cd ~/.claude/skills

# 克隆本 skill
git clone https://github.com/evanhan1995/claude-freshman-skill.git freshman
```

或者通过 Claude Code 插件市场（如果已收录）：

```bash
/plugin marketplace add evanhan1995/claude-freshman-skill
/plugin install claude-freshman-skill@freshman
```

## 前置依赖

Freshman 是一个**编排 skill**——它按顺序调用以下上游 skill。使用前请确保这些 skill 已安装：

| 必需 Skill | 来源 | 安装方式 |
|-----------|------|---------|
| `idea-refine` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | `npx skills add addyosmani/agent-skills` |
| `grill-me` | [mattpocock/mattpocock-skills](https://github.com/mattpocock/mattpocock-skills) | `npx skills add mattpocock/mattpocock-skills` |
| `spec-driven-development` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 同上 |
| `prototype` | [mattpocock/mattpocock-skills](https://github.com/mattpocock/mattpocock-skills) | 同上 |
| `incremental-implementation` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | 同上 |
| `review` (或 `code-review`) | 任一 code review skill | 系统内置或上述两包之一 |
| `handoff` | [mattpocock/mattpocock-skills](https://github.com/mattpocock/mattpocock-skills) | 同上 |
| `diagnose` | [mattpocock/mattpocock-skills](https://github.com/mattpocock/mattpocock-skills) | 同上 |
| `caveman` | [mattpocock/mattpocock-skills](https://github.com/mattpocock/mattpocock-skills) | 同上 |

## 使用

```
/freshman new     # 开始一个新功能
/freshman fix     # 修一个 bug
```

## 设计理念

- **给新手方向感**：不知道下一步该干嘛？让链带着你走
- **给老手自由度**：每个 gate 都可以跳过/调整，不被流程绑架
- **不给 AI 废话空间**：caveman 模式从 prototype 开始自动开启，砍掉冠词/填充词/客套话
- **融合社区最佳实践**：站在 Addy Osmani 和 Matt Pocock 的肩膀上，把他们的 skill 组合成完整工作流

## 致谢

本 skill 是一个编排层，核心能力来自以下创作者的 skill：

- [Addy Osmani](https://github.com/addyosmani) 的 [agent-skills](https://github.com/addyosmani/agent-skills)（idea-refine, spec-driven-development, incremental-implementation 等 23 个）
- [Matt Pocock](https://github.com/mattpocock) 的 [mattpocock-skills](https://github.com/mattpocock/mattpocock-skills)（grill-me, prototype, handoff, diagnose, caveman 等 14 个）

我只是把他们的优秀工作串成了一条新手友好的链。

## License

MIT
