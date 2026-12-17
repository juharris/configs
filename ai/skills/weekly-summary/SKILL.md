---
name: weekly-summary
description: Write a copyable weekly work summary from authored PRs, issues, reviews, Slack discussions, and meetings.
allowed-tools: Bash(date *)
---

# Weekly Work Summary

Follow the Companion Skills section of `AGENTS.md` for `<organization>-weekly-summary` when applicable.

Explain what changed and why it matters to company leadership.
Distinguish shipped work from proposals and work in progress.

## Discretion with private sources

Summaries are shared with colleagues and leadership, so use discretion when drawing from DMs, private channels, and 1:1 meetings.
It's fine to mention projects, themes, outcomes, and collaborators, e.g. "Nick and I discussed improving the token cache" is fine.
Don't quote private messages verbatim, and don't attach names to anything negative or sensitive (criticism, conflict, performance, hiring).
Keep it at the "what I worked on" level, not the "what was said" level.

## Gather work data

1. Use the requested period for every source.
   By default, cover the past seven days through now.
   Set `DATE` to the start date in `YYYY-MM-DD` format for discovery and check actual event timestamps against the period in the user's time zone.
   For the default period, `date -v-7d +%Y-%m-%d` (macOS) or `date -d "7 days ago" +%Y-%m-%d` (Linux) prints the start date.

2. Find authored PRs merged during the period across all repositories.

   ```
   gh search prs --author @me --merged-at ">=$DATE" --merged --json repository,title,body,url,number --limit 100
   ```

3. Find authored PRs opened during the period that are still open.

   ```
   gh search prs --author @me --created ">=$DATE" --state open --json repository,title,body,url,createdAt,number --limit 100
   ```

4. Find issues the user filed across all repositories.

   ```
   gh search issues --author @me --created ">=$DATE" --json repository,title,body,url,state,createdAt,number --limit 100
   ```

5. Find potential reviews and substantial discussions, including on older PRs.
   Check the user's review and comment timestamps before including an interaction.

   ```
   gh search prs --reviewed-by @me --updated ">=$DATE" --json repository,title,url,number --limit 100
   gh search prs --commenter @me --updated ">=$DATE" --json repository,title,url,number --limit 100
   ```

6. Deduplicate results by URL and read details for missing bodies, exact merge times, and review evidence.
   Follow up on truncated results and disclose any remaining gaps.

   ```
   gh pr view <number> --repo <owner/repo> --json title,body,url,state,mergedAt,createdAt,reviews,comments
   gh issue view <number> --repo <owner/repo> --json title,body,url,state,createdAt
   ```

7. Search Slack for the user's messages with many reactions or lengthy threads.
   Read the discussions to identify decisions, announcements, and contributions.
   Check the calendar for notable meetings and include verified outcomes alongside related work.

## Write the summary

Write the entire summary in a single Markdown code block for copying.
Start with the period and 3 to 5 highlights across repositories, Slack, and meetings.
For each repository, group linked items by outcome.
Link the repository, item number, and full title together.

- **Merged PRs** describe what changed and its impact.
- **Open PRs** describe the proposed change and current status.
- **Issues filed** explain the problem or proposal.
- **Notable reviews** summarize the user's contribution, especially approvals and change requests.

Finish with **Notable Slack Activity** and explain why each discussion mattered.
