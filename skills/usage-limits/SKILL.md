---
name: usage-limits
description: >-
  Answers questions about Claude plan usage limits in Claude Code and plans work around them. Load it before answering whenever the user quotes or mentions a limit message ("You've hit your weekly limit", "session limit", "Opus limit"), even for a quick question such as whether switching models helps or when it resets. Also use when their usage went up fast, they want to spend less of their plan, or a large task has to fit in the usage they have left. Not for API rate limits in the user's own application.
---

# Working within Claude usage limits

Give the user the next step for their situation, not a tour of every option. Answer in their language and keep it short.

## Ground rules

- You cannot see the user's remaining usage. Never guess a percentage, a reset time or a token allowance. When the answer depends on it, ask them to run `/usage` and tell you what it shows, or to paste the message they got.
- Never promise that a task will fit, or say how much a change will save.
- Plans and rules change. The facts here were checked on 2026-12-23. If the user reports something that differs, trust what their screen shows and point them to the official page named in [the reference](references/limits.md#official-pages).
- Buying credits, upgrading and changing settings are the user's decisions. Say what each does and what it costs them, and let them do it.
- This conversation uses their plan too. Answer questions about limits from this skill, without reading files or searching, unless the task being planned needs it.

## 1. Find out which case it is

| What the user says or shows | Go to |
| - | - |
| A message that a limit was hit | Step 2 |
| "Why did it go so fast?" | Step 3 |
| A big task ahead, or little usage left | Step 4 |
| "How do the limits work?" or "when do they reset?" | Answer from [the reference](references/limits.md) |

If it is unclear, ask one question: what does the message say, or what does `/usage` show?

## 2. A limit stopped them

Read the message literally. The right move depends on which limit it names:

- **Session limit or weekly limit:** shared by all models, so switching models does not help. They can wait for the reset time in the message, or use usage credits through `/usage-credits`, which cost extra.
- **Opus limit or Sonnet limit:** only that model family is stopped. Switching with `/model` to a model outside the family keeps them working. The first request after a switch re-reads the whole conversation without the cache, so in a long session a fresh one (`/clear`) that starts from a few lines the user writes is lighter. Before the switch, don't suggest `/compact` or a note written by you: both need the model that is blocked.
- **Monthly or individual spend limit, or a team budget:** this is about usage credits, not the plan's windows. They raise the limit in their usage settings, or ask their admin.
- **Overloaded (529) or "Server is temporarily limiting requests":** not their plan's limit. Try again in a few minutes.
- **A context or auto-compact warning:** not a usage limit. The conversation is long: `/compact` or `/clear`.

If a task was cut off, tell them that an open Claude Code session signed in with a subscription can continue by itself shortly after the reset, when the reset is less than 24 hours away. It has to stay open, and it can still stop at a permission prompt. `/rate-limit-options` shows the choices.

## 3. Usage climbed faster than expected

Ask them to open `/usage`. On a subscription it breaks recent usage down by what caused it, with recommendations; `d` and `w` switch between the last day and the last week. It counts only this computer, so claude.ai and other devices are missing from the breakdown.

Then look for the likeliest cause, using what you can already see in this conversation. Name one or two, not the whole list:

- **One long session for many tasks.** Every request sends the whole conversation, so even a one-line question draws usage for all of it. Fix: `/clear` between unrelated tasks, `/compact` within one.
- **Coming back after a long break.** The first message reprocesses the full context. Fix: `/compact` before leaving, or start fresh.
- **A lot of work running in parallel.** Each parallel worker carries its own context. Fix: run fewer at once, with narrow tasks and a smaller model for simple work.
- **Something running while they are away.** Scheduled tasks and loops send the full context each time they fire. Fix: stop the ones they don't need.
- **More model or effort than the task needs.** Fix: a lighter model through `/model`, or lower effort through `/effort`, for simple work.
- **Long standing instructions or connectors they don't use.** Both can add to what is sent with every request. Fix: look at `/context`, keep the project's memory file under about 200 lines, and turn off the connectors they don't need.

## 4. Fit a task into the usage that is left

1. Get the two numbers that matter from `/usage`: how much of the session and weekly limits is used, and when each resets. Both count at the same time, so the tighter one decides.
2. Split the work into pieces that each leave the project in a working state. For each piece give what gets done, how to check it, and whether it is light, medium or heavy. Say these are rough guesses.
3. Order them so the most valuable piece, or the one that unblocks the rest, comes first. Put heavy pieces right after a reset, and leave optional ones for last.
4. If the weekly limit is the tight one, waiting for the session reset does not help. Say so, and cut scope instead.
5. Agree on a stopping point before starting. When a piece is done, stop and ask whether to go on.

If they are nearly out in the middle of a task, stop starting new work. Finish or undo the current edit so nothing is left broken, then offer a handoff note they can paste into a new session: the goal, what is done, what is left, decisions made, files touched, and how to check it. A new session that starts from that note is lighter than resuming a long one.
