---
name: messaging-etiquette
description: Use this skill when sending or drafting messages on behalf of the user via Slack, other messaging platforms, or making social posts. Covers AI disclosure, tone, and formatting guidelines. Also covers GitHub PR commenting etiquette.
---

# Messaging Etiquette

Apply these rules to drafts, edits, and messages sent on the user's behalf.

## Drafts vs Sent Messages

- "draft a message", "write a draft", "make a draft": create a native Slack draft with `tool-gateway`'s `slack_send_message_draft` in the intended conversation, and set `thread_ts` to the parent timestamp for a threaded reply.
  A real draft appears in the compose box, where the user can review, edit, and send it, so do not just write proposed text in the chat.
- "send a message", "reply to X", "post in #channel": send with `playground-slack-mcp`'s `send_message`.
  If sending is unavailable, explain the limitation and provide the text in chat.
- For text to copy and paste, show the message in chat.
- When in doubt, prefer a draft, because the user can always send a draft but cannot un-send a message.
  Report what the tool confirmed, including whether it saved a draft or sent the message.

## AI Disclosure

Always identify the message as AI-generated.
Prefix every message with a robot emoji and disclosure text.
For a structured bot response that requires a literal value, such as Geekbot's single dash, send the value exactly as specified.
When a specific hint or direction from the user in the chat shaped the content, use the "influenced directly" variant.
This distinguishes messages where the user actively shaped the content from those where AI acted more autonomously.

Name the user in the disclosure, with their first name in Slack and their full name on GitHub.
Take the name from the user's instructions when they state it, otherwise from `git config user.name` or the messaging tool's profile of the current user.

**Slack examples:**

> 🤖 _This message was written by AI on behalf of <first name>._

> 🤖 _This message was written by AI, but influenced directly and reviewed by <first name>._

This applies to all messages: DMs and channel posts.

**GitHub examples:**

> 🤖 *This comment was written by AI on behalf of <full name>.*

> 🤖 *This comment was written by AI, but influenced directly and reviewed by <full name>.*

This applies to all comments: new threads, replies, and PR review comments.

## Tone

- Write in a professional, concise tone appropriate for the channel context.
- Do not use excessive emoji beyond the required 🤖 prefix.
- Prefer speaking in the active voice.
- Follow the punctuation rules in the Chat Responses section of `AGENTS.md`.

## Formatting

- In Slack, use markdown formatting (bold, italic, code blocks, links).
- Keep messages brief and to the point.
- When sharing links (PRs, issues, docs), include a short description of what the link is.
  Save people time so that they don't all need to click on the link to understand why it's relevant.

### Slack Tools Render Differently

Before calling any Slack tool or API to draft, send, or edit a message, read [slack-formatting.md](slack-formatting.md) next to this file.
It records verified differences between the tools: which link syntax each one renders, how `*bold*` flips between bold and italic depending on the tool, how to tell whether a draft was really created, and how to reply in threads and link to thread messages.

### Manual Slack Copy/Paste Blocks Shown in Chat

When writing a message block in chat for the user to manually copy and paste into Slack, prefer GitHub-style markdown links:

```md
[label](https://example.com)
```

The user copies from the chat, and this format survives that workflow better than Slack-native `<url|label>` links.
For native drafts, sends, and edits, follow the tool-specific link rules in [slack-formatting.md](slack-formatting.md).

## Tagging

Tagging people on Slack is helpful, but give them a brief summary and specific question if they are new to the thread and don't have activity in the thread yet.
Do not expect people to read the entire thread before responding, so make it easy for them to understand the context and what you're asking for when you tag them.

## Lists

Avoid numbered lists because people tend to later reference items by number instead of descriptive names, which can lead to confusion later.
Prefer bulleted lists with descriptive text for each item, so that people can reference items by their descriptive text instead of a number.

## References

Give references to documentation and code to support claims.
Prefer links such as links to GitHub or documentation, but relative file paths are also acceptable when appropriate and links cannot be determined.

## Pull Request Reviews

- **Never post PR-level comments**, such as with `gh pr comment`.
  PR-level comments are noise.
- **Keep new review feedback pending by default.**
  Create the pending review comment and tell the user it is ready for review.
  Do not submit an entire review unless the user explicitly asks to publish it.
- **Reply within an existing relevant thread; never create a duplicate thread as a workaround for missing draft-reply support.**
  Requests to reply to or elaborate on a specific comment follow the targeted-reply exception in [review-pr](../review-pr/SKILL.md#replies-to-existing-review-threads).
  That exception permits only the requested reply, and an explicit draft-only instruction still applies.
- **For new code findings, use line-level review comments** that point to specific code in the diff.
  Use `gh api` to create pending review comments on specific lines, as the review-pr skill describes.
- If there is no specific line the comment applies to, first reconsider whether the comment is necessary at all.
  If it is, attach it to the first changed file at the file level, not a specific line.
