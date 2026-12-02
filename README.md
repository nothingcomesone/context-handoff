# context-handoff

一个 Claude Code / Agent Skill：对话太长、换电脑、换 agent 之前，先写一份交接单，让新对话不用重讲就能接着做。

A Claude Code / Agent Skill (Chinese): before a long chat falls apart, write a short, verified handoff note so a fresh chat, another machine or another agent can pick up the work without re-explaining.

## 它做什么

- 在这件活的文件夹里写 `00_接续交接.md`：用户要什么、已定的事、做到哪、下一步、文件在哪、红线和坑。
- 每条“已完成”先核过再写（文件在不在、内容对不对、推送了没有），核不了的标“未核”。
- 用户的原话逐字引用，被否掉的方案也写上。
- 给出一行可以直接贴进新对话的开场白。
- 新对话接手时，先抽查几条“已完成”，再从“下一步”接着做。

## 安装

把 `context-handoff/` 文件夹放进你的 skills 目录，例如 `~/.claude/skills/context-handoff/`。

## 用法

在对话里说“写交接”“换新对话”“这个对话太长了”之类的话，或者直接说 `handoff`。

## 来源

思路来自 Jeff Su 的 newsletter（Context Handoff）。这份 skill 是在日常教学和备课工作里用出来的版本。

## 许可证

MIT，见 `LICENSE`。
