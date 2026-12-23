# How Claude usage limits work

Checked against the official pages below on 2026-12-23. Anthropic can change limits at any time, and none of these pages gives a plan's allowance in tokens or messages.

## The limits

| Limit | What it covers | When it resets |
| - | - | - |
| Session (5-hour) | All models | Five hours after the first message that opened the window |
| Weekly | All models | At a fixed day and time assigned to the account |
| Opus or Sonnet | That model family only | At the time in the message |
| Fable, weekly | Fable models, on plans that include them | Shown in Settings, Usage |

- Session and weekly usage count at the same time. A burst of heavy work can use up the weekly limit before the session window resets.
- claude.ai, Claude Desktop and Claude Code draw on the same limits.
- How much a request uses depends on the length of the conversation, the model, the effort level, and the tools and files involved.
- Verified accounts on the Ultra plan have no 5-hour limit.
- Team limits are per member and can't be pooled. Some Team plans also have a limit shared by the whole team.
- Usage-based Enterprise plans and API keys have no session or weekly limits. They pay per use.

## Where to see usage

- In Claude Code: `/usage`
- In the Code tab of Claude Desktop: the usage ring, under the prompt box or next to the name at the bottom of the sidebar
- On the web: Settings, then Usage

## After a limit

- **Wait.** Claude Code can wait in an open session and continue shortly after the reset. This is on by default for subscriptions. It doesn't start by itself when the reset is more than 24 hours away, and it stops after three automatic continues in a row. If the computer slept for more than about 30 minutes and the limit reset meanwhile, it waits for Enter.
- **Wrap up.** When the 5-hour limit arrives in the middle of a task, Claude may keep working briefly to reach a stopping point. That work counts toward the weekly limit, and not every account has it.
- **Usage credits.** Paid separately at API rates, with a monthly spend limit the user can set. They don't change when the plan's limits reset. On Team and Enterprise plans an admin turns them on.
- **Upgrade.** A higher plan has higher limits.

## Official pages

- [How usage and length limits work](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work)
- [Usage limit best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices)
- [Usage credits for paid plans](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans)
- [Manage costs in Claude Code](https://code.claude.com/docs/en/costs)
- [Usage limit messages in Claude Code](https://code.claude.com/docs/en/errors#youve-hit-your-session-limit)
- [Wait for a usage limit to reset](https://code.claude.com/docs/en/interactive-mode#wait-for-a-usage-limit-to-reset)
