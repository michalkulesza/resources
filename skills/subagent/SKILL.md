---
name: subagent
description: Hand a task to an Opus orchestrator subagent that delegates pieces to Haiku, Sonnet or Opus workers by difficulty to save tokens. Run as /subagent followed by the task.
argument-hint: [task description]
disable-model-invocation: true
---

Do not work on the task yourself and do not read any files. Your only job is one Agent tool call, then a one-line reply.

Call the Agent tool with:
- subagent_type: "general-purpose"
- model: "opus"
- run_in_background: true
- description: a 3-5 word summary of the task
- prompt: exactly this, with the task pasted verbatim (include any image or pasted context the user attached, described in words if needed):

  Read ~/.claude/skills/subagent/ORCHESTRATOR.md and follow it.

  Task: $ARGUMENTS

Then reply with one line naming the agent you started.

## While it runs and after
- Keep the main thread quiet: do not read files, run commands or investigate the task yourself. Do not poll the agent's output file.
- When its result arrives, relay it to the user in your own words: what was done, what was verified, what needs the user. Do not paste its raw report.
- Any later user message about that task (answers to its questions, corrections, "also do X", "commit it") goes to the same agent with SendMessage, verbatim plus any needed context, instead of you doing the work. Reply with one line saying you passed it on.
- If the user's message is clearly about something else, handle it normally.
