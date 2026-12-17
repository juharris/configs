---
name: morning-focus
description: Build a morning briefing from PRs, reviews, issues, Slack, calendar, internal project activity, and messages from others, especially the manager, then recommend a top-3 focus list for today.
---

# Morning Focus

Produce a concise morning briefing that tells the user what to focus on today.
Lead with the top 3 priorities, followed by the evidence from GitHub, Slack, Google Calendar, and Shopify internal Vault.

Follow the Companion Skills section of `AGENTS.md` for `<organization>-morning-focus` when applicable.

## Principles

- **Batch independent lookups.**
  Use the results to scope follow-up queries for individual PRs and threads.
- **Silence is a signal.**
  An item with no recent activity from the user that others are waiting on is a higher priority than a noisy thread they are already engaged in.
- **Who is blocked on the user?**
  Teammates waiting on the user's review, reply, or decision outrank work only the user cares about.
- **Don't parrot raw data.**
  Every item in the output must carry an interpretation (why it matters, who's blocked, what's stale), not just a title and link.
- **Be terse.**
  Each bullet is one line, with no preamble and no closing summary.

## Step 0: Name the conversation

Before gathering any signals:

1. Run `date '+%a %b %d'`.
2. Rename the current chat, task, or conversation with the host's native title capability, using the title `[daily] <day> <month> <date>`, for example `[daily] Tue Aug 25`.
   In Codex, use the Codex app's `set_thread_title` tool and omit `threadId` to target the current task.

Do not defer the rename until after gathering signals or writing the briefing.
If the rename fails, times out, or is unavailable, say so in one line and continue with the briefing.

## Step 1: Compute dates and look up identities (in parallel)

Run all of the following in one tool-call batch:

1. `date +%Y-%m-%d` for today's date.
2. Compute the 3-day lookback cutoff in the user's time zone.
   On macOS, use `date -v-3d +%Y-%m-%dT%H:%M:%S%z`.
   Set `DATE_3D` to the cutoff's `YYYY-MM-DD` date for discovery.
3. Get the current user's Vault profile.
   The response already includes their **Slack ID** and **manager's ID and name**, so a separate Slack user lookup is not needed.
4. `gh api user --jq .login` for the user's GitHub login.

## Step 2: Gather signals (in parallel)

Start the independent searches together.
Flag material gaps in coverage when a source fails or truncates results.

### GitHub: PRs and issues

If the installed CLI rejects a `--json` field, check the field list in that command's `--help`, or run the command with `--json _` to print it, then retry.

- **My open PRs (authored):**
  `gh search prs --author @me --state open --json repository,title,url,number,createdAt,updatedAt,isDraft,commentsCount --limit 50`
- **PRs assigned to me (I may not be the author):**
  `gh search prs --assignee @me --state open --json repository,title,url,number,author,createdAt,updatedAt,isDraft,commentsCount --limit 50`
  Merge these with the authored list under "My PRs", deduping by `url`.
  Keep drafts here, because they are still the user's to drive.
  **For each non-draft PR in this merged list, fetch the real state** so you know what action is actually needed:
  `gh pr view <number> --repo <owner/repo> --json reviewDecision,statusCheckRollup,mergeable,mergeStateStatus,latestReviews`
  Phrase the bullet around the concrete next action the state implies:
  - For an approved PR with green CI, check the provider's merge state and any queue requirements before saying it is ready to land.
  - `reviewDecision == "CHANGES_REQUESTED"`: name the reviewer whose feedback is outstanding so the user knows whose concerns to address.
  - Any failing check in `statusCheckRollup`: name the failing checks so the user can go straight to them.
  - If a review has been outstanding for several days, consider whether a nudge is warranted.
  - Draft: mention age only if it's old enough to warrant deciding whether to park it.
  Report the actual state the API returned.
  If GitHub changes its vocabulary or adds a new state, describe it directly rather than forcing it into a predetermined tag.
- **Current review requests**, including requests made again after a previous review:
  `gh search prs --review-requested @me --state open --draft=false --json repository,title,url,number,author,updatedAt --limit 50`
- **Recently updated PRs the user reviewed** (potential re-review asks):
  `gh search prs --reviewed-by @me --state open --draft=false --updated ">=$DATE_3D" --json repository,title,url,number,author,updatedAt --limit 50`
  Combine both review searches by URL and check each candidate with
  `gh pr view <url> --json reviewDecision,reviewRequests,latestReviews,commits`.
  Include a PR under "PRs awaiting my review" when the user is in `reviewRequests`, because the ball is with them even after an earlier approval.
  Otherwise include it only when all of these hold:
  1. `reviewDecision != "APPROVED"`, because an approved PR is green and nobody is blocked.
  2. The user's latest review (the entry in `latestReviews` whose `author.login` is the user's GitHub login) has `state` of `COMMENTED` or `CHANGES_REQUESTED`, not `APPROVED`.
  3. The last commit's `committedDate` (from `commits[-1]`) is later than the user's review `submittedAt`, meaning the author has pushed something since that feedback.
  GitHub does not invalidate an existing approval when the author pushes new commits (unless the repo enforces it), so a later commit after an APPROVED review is still not waiting on the user.
- **Issues assigned to me:**
  `gh search issues --assignee @me --state open --json repository,title,url,number,updatedAt --limit 50`
- **Issues mentioning me recently, across all repos:**
  `gh search issues --mentions @me --state open --updated ">=$DATE_3D" --json repository,title,url,number,updatedAt --limit 30`

### Slack: overnight and the last 3 days

Slack pictures and screenshots are optional; missing image access is not a failure of the required Slack integration.
Continue with text and documents without requesting reconnection solely for pictures, and disclose material evidence gaps without inferring image contents.

- Fetch all unread DMs, mentions, and threads.
- Fetch outstanding saved Slack tasks and reminders (filter for saved or open items).
- Fetch the user's own recent Slack messages since the 3-day cutoff, to detect threads they replied to that now have follow-ups.
  Use `count: 50` or lower, because higher counts can exceed the token limit.
  If the response reports truncation with a file path, read that file in chunks rather than retrying with the same count.
- Search Slack for messages from the user's manager over the last 3 days that need attention.
  Use `from:@manager.handle after:YYYY-MM-DD` (plain date, no time).
  Do not combine `from:` and `to:` in the same query, because Slack search returns no results for that pattern.
  Instead rely on `from:@manager`, then filter to threads that mention the user or are in DMs with them.
  If the manager's Slack handle isn't available, search Slack users by the manager's name to find it.

### Calendar: today's schedule

- Fetch the calendar events between 2 days ago and 3 days from now, including attendees.

### Vault: active work context

- Fetch the user's Vault contributions since the 3-day cutoff, meaning active Vault projects and recent contributions.
  Use this to identify which projects they are currently driving.

## Step 3: Identify unaddressed items

Cross-reference the raw data to find what actually needs attention.
An item is "unaddressed" when:

- **PRs I authored or am assigned to:** someone commented or requested changes in the last 3 days and the user hasn't pushed a commit or reply since.
- **PRs awaiting review:** prioritize requests outstanding for more than 24 hours or followed by a reminder.
  Use the request event to measure time waiting when available.
- **Issues:** assigned to the user with no linked PR or recent comment from them.
- **Slack threads:** someone asked the user a question or mentioned them, and their user ID does not appear in the replies after the mention.
- **Manager messages:** any DM or mention from the manager without a reply from the user in the same thread.
- **Saved items:** due today or overdue.

Skip items where the user has clearly already responded or where the thread has since concluded.

## Step 4: Produce the briefing

Output in this exact structure.
Use GitHub-flavored markdown.
No emojis unless the user's tone elsewhere uses them.

```
# Morning focus for <YYYY-MM-DD>

## Top 3
1. **<Title>**: <one-line reasoning: who's blocked, what's stale, why it matters>. <link>
2. ...
3. ...

## Calendar today
- <HH:MM to HH:MM> <title>: <note if prep needed or if it eats a focus block>
- ...

## My PRs
- [<repo>#<number>: <full title>](<url>) <current state and next action>
- ...

## PRs awaiting my review
- <age> [<repo>#<number>: <full title>](<url>) by <author> <why it matters>
- ...

## Issues
- [<repo>#<number>: <full title>](<url>) <next action>
- ...

## Unaddressed Slack
- **<channel or DM>**: <one-line summary of what's unanswered> (from <person>, <age>)
- ...

## From <manager name>
- <one-line summary> (<age>, <link or channel>)
- ... (omit this section entirely if nothing)

## Active Vault projects
- <project title>: <current phase or status, recent activity note>
- ...
```

### Rules for the top 3

- Pick from across sections, so the top 3 reflects real priorities, not one source.
- Each item's reasoning must name a concrete consequence: "<person> is blocked", "release cutoff is <date>", "production issue", "stale 5d and legal needs a decision", etc.
- If a manager message is unaddressed, it is almost always in the top 3 unless clearly FYI.
- If there are fewer than 3 genuinely important items, say so rather than padding.

### Rules for the sections

- **Omit any section that has no items.**
  An empty "## Issues" section is noise.
- Cap each section at about 7 items.
  If there are more, list the 7 most recent or highest-priority and add a `- … and N more` line.
- Age format: `<Nd>` for days, `<Nh>` for hours.
  Use the most recent activity time, not creation time.
- Link every PR and issue with its repository, number, and full title, including in the top 3.
  Link Slack items directly to the relevant message or thread.

## Step 5: Offer next actions

After the briefing, ask the user one short question: whether they want to dive into the first item of the top 3, see more context on a specific item, or dismiss the briefing.
Do not auto-start any follow-up work.
