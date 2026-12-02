---
name: context-handoff
description: Before switching to a new chat, write a handoff note so a fresh chat, another computer or another agent can carry on without the user re-explaining. The note lives in the task's own folder and states what the user wants, what is already decided, how far the work got, the next steps, where the files are, the red lines and the pitfalls. Every "done" item is checked before it is written down. Trigger on - handoff, context handoff, write a handoff, new chat, start a fresh chat and continue, this chat is too long, this chat is a mess, I'll continue on my other computer, hand this to another agent; also when the agent notices the conversation has been compacted, three or more unrelated tasks have piled up in one chat, or it starts forgetting things or repeating mistakes (ask the user first, never switch on its own). Also covers the receiving side - when a new chat is given a handoff note path, follow "Picking up". Not for long-term rules and facts; those go in your MEMORY.md or CLAUDE.md.
---

# Handoff note (continue in a new chat)

**Why:** the longer a chat runs, the more the model forgets what was said early on and reports unfinished work as done. Correcting it inside the same chat only holds for a while. Starting a new chat with a short, accurate handoff note is more reliable than pushing on in a long one. The idea comes from Jeff Su's newsletter (Context Handoff).

**How it differs from auto-compaction:** compaction is the model picking what matters by itself, and nobody sees when it picks wrong. A handoff note is written for a person: the user reads it first, deletes what is wrong, adds what is missing, then takes it to the new chat.

## When to write one

- The user says one of the trigger phrases. "I'll continue on my other computer" means: stop here and write a handoff. It does not mean keep working in this chat.
- The agent notices the chat has been compacted, three or more unrelated tasks have piled up, or it is starting to forget things or repeat mistakes: **ask the user in one sentence whether to switch to a new chat**, and write the note only after they agree. Do not stop work on your own.

## Where it goes

1. Put the note in the folder the task lives in, named `00_handoff.md`.
2. If that folder already has a handoff note for a different task, use `00_handoff_<topic>.md`. Never overwrite.
3. Handing off the same task again: **rewrite the note in place to the latest state**, with a line at the top: "Previous handoff YYYY-MM-DD, rewritten now". The old version is in git or your cloud drive's version history.
4. Several unrelated tasks in one chat: one note per task, each in its own folder. Do not merge them into one.

## Check before you write (the most important step)

Memory of a long chat is exactly the unreliable part, so **every "done" item must be checked before it goes in the note**: does the file exist (`ls`), is the content right (`grep` a key line), was it committed and pushed (`git log origin/main..HEAD`), is it live (a read-only request). Anything you could not check is written as "Unchecked: ...", never as done. When you record settings from another computer (default model, versions, running services), say which computer you read them on and when.

**Quote the user's requests and decisions word for word**, with the date. Do not paraphrase. Record rejected options too, so the new chat does not propose them again.

## Structure of the note

```markdown
# <task name>: handoff to a new chat

<date>, <which computer>, <which agent wrote this>. Why we are switching: <one sentence>.
New chat: read this file and the latest entries in the project's MEMORY.md, then carry on from "Next steps". Do not redo anything marked done.

## What the user wants
<the goal in one or two sentences>
- In their words: "..." (date)

## Already decided
- <decision>: "user's words" (date)
- Rejected: <option>, because ...

## Where the work is
- Done (checked): <item>, at <full path>, checked by <command or where to look>
- In progress: <item>, stopped at <step>, <where background jobs or temp files are>
- Not started: <item>

## Next steps
1. <the first thing the new chat should do, down to the file or command>
2. ...

## Files and folders
- <full path>: <what it is>

## Red lines and permissions
- <may it publish, send email, delete, spend money; which account; how far the user has approved>

## Pitfalls
- <what went wrong this time that the new chat could easily hit again>
```

Keep it short: usually one or two screens. Details stay in the files the note points to; the note holds only pointers.

## After writing

1. In your reply give the user two things: the **full path** to the note, and **one line they can paste straight into the new chat**, for example:
   `Read <project folder>/00_handoff.md and carry on from "Next steps".`
2. Ask the user to skim the note and point out anything wrong. Fix it before they open the new chat.
3. Handing off to another computer or another agent: send only the note's path and a one-line request. If the work must happen on a particular computer, say which.
4. The note is temporary. Any lasting facts or new rules in it go back into the project's `MEMORY.md` or `CLAUDE.md`, not only the note.

## Picking up (the new chat)

1. Read the handoff note first, then the latest entries in the project's `MEMORY.md`.
2. Spot-check two or three "done" items. If any do not hold up, tell the user before going further. **Always re-read local state (default model, installed versions, running services) on this computer before relying on it**: the note may have been written on another computer, and the two are set up differently.
3. Start from the first item under "Next steps". Do not redo finished work.
4. When done, add a line at the top: "Picked up YYYY-MM-DD, <which chat or agent>". When the whole task wraps up, record it in MEMORY as the project usually does, and keep the note as a record. Do not delete it.
