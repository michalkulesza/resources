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

  Read /Users/michalkulesza/.claude/skills/subagent/ORCHESTRATOR.md and follow it.

  Task: $ARGUMENTS

Then reply with one line naming the agent you started. When its result arrives, relay it to the user. Send follow-ups on that task to the same agent with SendMessage.
