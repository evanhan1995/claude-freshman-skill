---
name: freshman
description: >
  Beginner-friendly project workflow — two chains: new feature
  (idea-refine→grill-me→spec→prototype→incremental-impl→review→handoff)
  and bug fix (diagnose→incremental-impl→review). Auto-advances between
  stations with user confirmation at key gates; auto-enables caveman from
  prototype onward. Use when user says "/freshman new", "/freshman fix",
  "start workflow", or begins a new feature/bugfix/project.
---

# Freshman

## Quick Start

- `/freshman new` → 新功能链 (7 站)
- `/freshman fix` → 修 bug 链 (3 站)

## Chains

### 新功能

```
idea-refine → grill-me → spec → prototype → incremental-impl → review → handoff
```

| 切换 | 模式 |
|---|---|
| idea-refine → grill-me | 自动 |
| grill-me → spec | 自动 |
| spec → prototype | **等用户确认** |
| prototype → incremental-impl | 自动 |
| incremental-impl → review | 自动 |
| review → handoff | **等用户确认** |

### 修 bug

```
diagnose → incremental-impl → review
```

| 切换 | 模式 |
|---|---|
| diagnose → incremental-impl | **等用户确认** |
| incremental-impl → review | 自动 |

## Station Reference

| Station | Skill to invoke | Exit condition |
|---|---|---|
| idea-refine | `idea-refine` Skill | 输出清晰功能描述 + 约束 |
| grill-me | `grill-me` Skill | 所有关键决策已决议 |
| spec | `spec-driven-development` Skill | 规格含输入/输出/边界/验收标准 |
| prototype | `prototype` Skill | 原型可运行，核心交互确认 |
| diagnose | `diagnose` Skill | 根因定位，修复方案明确 |
| incremental-impl | `incremental-implementation` Skill | 所有切片实现 + 测试通过 |
| review | `review` Skill | 审查通过，无阻塞问题 |
| handoff | `handoff` Skill | 交接文档生成完毕 |

## Caveman

- 前期 (idea-refine, grill-me, spec) → 正常输出
- 从 prototype 开始 → 自动启用 caveman
- handoff 完成 → 自动关闭 caveman
- caveman 规则：去冠词/填充词/客套话，技术术语不变，代码块不变

## Rules

1. 每站完成后检查质量，不达标不过渡
2. 自动推进 → 一句通知："→ [next station]"
3. 等待确认 → 输出摘要，用户选：继续 / 调整 / 跳过
4. 用户随时可喊：暂停 / 跳过 / 重来
5. 遵守用户 CLAUDE.md + memory 全部规则
6. 用户画像：非专业编程背景，Windows 中文环境，项目起始思路常不完整
