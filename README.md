# UsagePeek Limits Guide

A free skill for Claude Code that helps you work within your Claude plan's usage limits. It is text only: instructions for Claude, with no code.

## What it helps with

- **A limit stopped you.** It reads the message you got, tells you which limit it is, and gives you the move that works for that one. Switching models helps with an Opus or Sonnet limit, for example, and does nothing for a session or weekly limit.
- **Your usage went up too fast.** It helps you read `/usage` and find the one or two habits behind it.
- **You have a big task and little usage left.** It splits the work into pieces that each leave your project working, puts the important ones first, and agrees on where to stop. If you run out in the middle, it writes a handoff note for the next session.

## Use it

Ask in your own words, in any language. For example:

- "It says I've hit my weekly limit. Can I switch to Sonnet and keep going?"
- "I'm at 70% of my session limit after an hour. What is using it?"
- "I have about a third of my weekly limit left and this migration to finish. Plan it."

You can also call it by name with `/usagepeek-limits:usage-limits`.

## What it can't do

It can't see how much usage you have left, so it asks you to run `/usage` when that matters. It doesn't raise or get around any limit, and it doesn't know your plan's allowance in tokens, because Anthropic doesn't publish it. Its facts come from Anthropic's public documentation, checked on December 23, 2026: [how limits work](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work), [best practices](https://support.claude.com/en/articles/9797557-usage-limit-best-practices), [usage credits](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans) and [managing costs in Claude Code](https://code.claude.com/docs/en/costs).

## What it reads, runs and sends

Nothing. The plugin is a set of Markdown files that Claude reads when you ask about limits. It collects no data and makes no network requests. Using it counts toward your limits like any other conversation. [Privacy policy](https://usagepeek.com/privacy#usagepeek-limits).

## About

Made by UsagePeek AI. It is not affiliated with or endorsed by Anthropic. Questions: support@usagepeek.com.

## License

MIT
