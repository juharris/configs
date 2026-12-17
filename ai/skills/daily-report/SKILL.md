---
name: daily-report
description: Summarize today's work for a daily report and handle Geekbot standup questions when requested.
allowed-tools: Bash(date *), Bash(sleep *)
---

# Daily Report

For a summary alone, gather today's work and return the summary in chat.
For `/daily-report` or a requested Geekbot check-in, find the current unanswered question and follow the conversation below.
Load `messaging-etiquette` before drafting or sending.
If the user requests a draft, stop after drafting the current answer.

Follow the Companion Skills section of `AGENTS.md` for `<organization>-daily-report` when applicable.

## Step 1: Read the conversation and gather work data in parallel

1. For a check-in, read back to the start of the current Geekbot exchange in the DM.
2. Use [weekly-summary's collection steps](../weekly-summary/SKILL.md#gather-work-data) with `DATE` set to today using `date +%Y-%m-%d`.
   Include PRs merged today even if they opened earlier.

## Step 2: Determine which question is unanswered

Analyze the conversation to find the first Geekbot question that has no user reply after it:

- Look for non-Geekbot messages between Geekbot's questions to identify already-answered questions.
- If Geekbot asks another question after an interactive mood question, treat the mood question as already answered.
  Slack history does not always expose the selected interactive button value, but Geekbot advancing to the next question proves the user completed it.
- Only respond to the first unanswered question.
- Do not re-answer questions the user already responded to.

## Step 3: Answer the unanswered question

### "How did you feel today?" or "How are you feeling today?": skip, do not answer

This question uses interactive buttons in Slack.
Tell the user to pick their answer in Slack, then re-run the skill.
Do not send a text message for this question.

### "What did you work on today?"

Use the work data gathered in Step 1 to compose a summary.

- Use plain Slack text, not Markdown: short • bullets, leading with the most impactful work, and explaining why it matters.
- Include merged and open PRs, issues filed today, notable reviews, Slack discussions, and meetings.
  Omit empty categories.
- Use Slack's `<url|label>` links for native drafts.
- Follow [weekly-summary's discretion rules](../weekly-summary/SKILL.md#discretion-with-private-sources).
  Name people only when ownership or credit matters.

### "What will you work on today?"

Use the user's stated plans and confirmed commitments for today.
If their plans are unclear, ask them before answering.

### "Is there anything blocking your progress?"

Use the single dash `-` as Geekbot's empty answer unless the user supplies a blocker for the check-in.

### Geekbot's closing thanks, such as "Thanks <first name>! You are the best!": stop, do not respond

This is Geekbot confirming the report is published.
Do not reply.

## Step 4: Wait and check for follow-up questions

After sending, wait about 10 seconds and read the DM again.
Continue only when Geekbot asks a new question.
If delivery is uncertain, check for the user's reply before retrying and stop if the result is still unclear.
