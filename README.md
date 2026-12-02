# context-handoff

A Claude Code / Agent Skill: before a chat gets too long, or before you move to another computer or another agent, write a short, verified handoff note so the next chat can carry on without you re-explaining everything.

## What it does

- Writes `00_handoff.md` in the task's folder: what you want, what is decided, how far the work got, next steps, where the files are, red lines and pitfalls.
- Checks every "done" item before writing it down (does the file exist, is the content right, was it pushed). Anything it could not check is marked "Unchecked".
- Quotes your requests and decisions word for word, and records rejected options too.
- Gives you one line to paste into the new chat.
- When a new chat picks up a note, it spot-checks a few "done" items first, then starts from "Next steps".

## Install

Copy the `context-handoff/` folder into your skills directory, for example `~/.claude/skills/context-handoff/`.

## Use

Say "write a handoff", "start a new chat", "this chat is too long", or just `handoff`.

## Credit

The idea comes from Jeff Su's newsletter (Context Handoff). This version grew out of everyday teaching and lesson-prep work.

## License

MIT, see `LICENSE`.
