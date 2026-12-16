---
name: morning-focus
description: Build a morning briefing from PRs, reviews, issues, Slack, calendar, internal project activity, and messages from others, especially the manager, then recommend a top-3 focus list for today.
---

# Morning Focus

Produce a concise morning briefing that tells Justin Harris (GitHub alias: juharris) what to focus on today.
Gather signals from GitHub, Slack, Google Calendar, and Shopify internal Vault in parallel, then synthesize them into clear sections followed by a top-3 focus list.

Before gathering evidence, load the applicable installed organization or provider companion skill for this workflow, such as `<organization>-morning-focus`.
Apply its provider discovery, commands, and links to the resources it covers; GitHub examples below apply only to GitHub resources.
Keep this skill's exact briefing structure.
If a companion already loaded this skill, continue the combined workflow without reloading either skill or repeating completed steps.

## Principles

- **Parallelize aggressively.**
  All the data-gathering tool calls are independent, so issue them in a single batch.
- **Silence is a signal.**
  An item with no recent activity from Justin that others are waiting on is a higher priority than a noisy thread he is already engaged in.
- **Who is blocked on Justin?**
  Teammates waiting on his review, reply, or decision outrank work only he cares about.
- **Don't parrot raw data.**
  Every item in the output must carry Justin's interpretation (why it matters, who's blocked, what's stale), not just a title and link.
- **Be terse.**
  Each bullet is one line, with no preamble and no closing summary.

## Step 0: Name the conversation

Before gathering any signals:

1. Run `date '+%a %b %d'`.
2. Rename the current chat, task, or conversation with the host's native title capability, using the title `[daily] <day> <month> <date>`, for example `[daily] Tue Aug 25`.
   When running in Codex, call `codex_app__set_thread_title` with that title and omit `threadId` to target the current task.
3. Wait for the rename operation to return successfully before continuing.

Do not defer the rename until after gathering signals or writing the briefing.
If the rename fails or hangs, or the host offers no tool to rename the conversation, as Claude Code does not, say so in one line and continue with the briefing.

## Step 1: Compute dates and look up identities (in parallel)

Run all of the following in one tool-call batch:

1. `date +%Y-%m-%d` for today's date.
2. `date -v-3d +%Y-%m-%dT%H:%M:%S%z` for the 3-day lookback cutoff (macOS).
3. Get Justin's Vault profile (current user).
   The response already includes his **Slack ID** and **manager's ID and name**, so a separate Slack user lookup for Justin is not needed.

## Step 2: Gather signals (in parallel)

Fire all of these in one batch.
Do not serialize them.

### GitHub: PRs and issues

`gh search prs` and `gh pr view` expose different `--json` fields.
If a query errors with "Unknown JSON field", run the same command with an invalid field (e.g. `--json _`) to get the current list of valid fields, then retry.
Do not hardcode field lists from memory.
In particular, review decision and CI status are typically only available on `gh pr view <number> --repo <owner/repo>`, so follow up per PR on the 1 to 3 most interesting open PRs (usually the most recent non-draft PR awaiting review).

- **My open PRs (authored):**
  `gh search prs --author @me --state open --json repository,title,url,number,createdAt,updatedAt,isDraft,commentsCount --limit 50`
- **PRs assigned to me (I may not be the author):**
  `gh search prs --assignee @me --state open --json repository,title,url,number,author,createdAt,updatedAt,isDraft,commentsCount --limit 50`
  Merge these with the authored list under "My PRs", deduping by `url`.
  Keep drafts here, because they are still Justin's to drive.
  **For each non-draft PR in this merged list, fetch the real state** so you know what action is actually needed:
  `gh pr view <number> --repo <owner/repo> --json reviewDecision,statusCheckRollup,mergeable,latestReviews`
  Use the raw state to decide what to say, and do not invent fixed tags.
  Phrase the bullet around the concrete next action the state implies:
  - `reviewDecision == "APPROVED"` with CI green and `mergeable == "MERGEABLE"`: the PR is ready to land.
    Say so plainly and surface it; this often belongs in the top 3.
  - `reviewDecision == "CHANGES_REQUESTED"`: name the reviewer whose feedback is outstanding so Justin knows whose concerns to address.
  - Any failing check in `statusCheckRollup`: name the failing checks so Justin can go straight to them.
  - No review yet and age over a few days: note that reviewers haven't looked, and consider whether a nudge is warranted.
  - Draft: mention age only if it's old enough to warrant deciding whether to park it.
  Report the actual state the API returned.
  If GitHub changes its vocabulary or adds a new state, describe it directly rather than forcing it into a predetermined tag.
- **PRs genuinely awaiting my first review** (requested reviewer and I have never submitted a review):
  `gh search prs --review-requested @me --state open --draft=false --json repository,title,url,number,author,createdAt,updatedAt --limit 50 -- '-reviewed-by:@me'`
  The `-reviewed-by:@me` negation matters because `--review-requested @me` alone returns every PR where Justin is on the reviewer list, and GitHub does not remove him from that list after he approves.
  Adding `-reviewed-by:@me` filters out PRs he's already reviewed in any state (APPROVED, COMMENTED, or CHANGES_REQUESTED).
  Syntax: all `gh` flags, including `--json` and `--limit`, must come before the `--` separator.
  The `--` ends flag parsing, and the quoted `'-reviewed-by:@me'` is passed through as a raw GitHub search qualifier.
  A `--json` after `--` is treated as a literal query string and yields tabular output instead of JSON.
  These PRs are safe to list under "PRs awaiting my review" with no further filtering, because by construction the ball is with Justin.
- **PRs I've reviewed recently that the author may have pushed back on** (potential re-review asks):
  `gh search prs --reviewed-by @me --state open --draft=false --updated ">=$DATE_3D" --json repository,title,url,number,author,updatedAt --limit 50`
  The search layer cannot tell whether the author pushed new commits after Justin's last review, so per-PR follow-up is required:
  `gh pr view <number> --repo <owner/repo> --json reviewDecision,latestReviews,commits`
  Then include the PR under "PRs awaiting my review" only if all of these hold:
  1. `reviewDecision != "APPROVED"`, because an approved PR is green and nobody is blocked.
  2. Justin's latest review (the entry in `latestReviews` where `author.login == "juharris"`) has `state` of `COMMENTED` or `CHANGES_REQUESTED`, not `APPROVED`.
  3. The last commit's `committedDate` (from `commits[-1]`) is later than Justin's review `submittedAt`, meaning the author has actually pushed something since his feedback.
  If any condition fails, drop it.
  GitHub does not invalidate an existing approval when the author pushes new commits (unless the repo enforces it), so a later commit after an APPROVED review is still not blocking Justin.
- **Issues assigned to me:**
  `gh search issues --assignee @me --state open --json repository,title,url,number,updatedAt --limit 50`
- **Issues mentioning me recently, across all repos:**
  `gh search issues --mentions @me --state open --updated ">=$DATE_3D" --json repository,title,url,number,updatedAt --limit 30`

### Slack: overnight and the last 3 days

Slack pictures and screenshots are optional; missing image access is not a failure of the required Slack integration.
Continue with text and documents without requesting reconnection solely for pictures, and disclose material evidence gaps without inferring image contents.

- Fetch all unread DMs, mentions, and threads.
- Fetch outstanding saved Slack tasks and reminders (filter for saved or open items).
- Fetch Justin's own recent Slack messages since the 3-day cutoff, to detect threads he replied to that now have follow-ups.
  Use `count: 50` or lower, because higher counts can exceed the token limit.
  If the response reports truncation with a file path, read that file in chunks rather than retrying with the same count.
- Search Slack for messages from his manager over the last 3 days that need attention.
  Use `from:@manager.handle after:YYYY-MM-DD` (plain date, no time).
  Do not combine `from:` and `to:` in the same query, because Slack search returns no results for that pattern.
  Instead rely on `from:@manager`, then filter to threads that mention Justin or are in DMs with him.
  If the manager's Slack handle isn't available, search Slack users by the manager's name to find it.

### Calendar: today's schedule

- Fetch the calendar events between 2 days ago and 3 days from now, including attendees.

### Vault: active work context

- Fetch Justin's Vault contributions since the 3-day cutoff, meaning active Vault projects and recent contributions.
  Use this to identify which projects he is currently driving.

## Step 3: Identify unaddressed items

Cross-reference the raw data to find what actually needs attention.
An item is "unaddressed" when:

- **PRs I authored or am assigned to:** someone commented or requested changes in the last 3 days and Justin hasn't pushed a commit or reply since.
- **PRs awaiting review:** requested more than 24 hours ago with no review from Justin, or the author pinged again after a prior review.
- **Issues:** assigned to Justin with no linked PR or recent comment from him.
- **Slack threads:** someone asked Justin a question or mentioned him, and his user ID does not appear in the replies after the mention.
- **Manager messages:** any DM or mention from the manager without a reply from Justin in the same thread.
- **Saved items:** due today or overdue.

Skip items where Justin has clearly already responded or where the thread has since concluded.

## Step 4: Produce the briefing

Output in this exact structure.
Use GitHub-flavored markdown.
No emojis unless Justin's tone elsewhere uses them.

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
- <emoji-free status tag such as [stale 3d]> <title> (<repo>#<number>): <what's needed from me>
- ...

## PRs awaiting my review
- <age> <title> (<repo>#<number>) by <author>: <why it matters>
- ...

## Issues
- <title> (<repo>#<number>): <next action>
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
- Link format: use the `[text](url)` markdown link style so the output is clickable in IDE and terminal.

## Step 5: Offer next actions

After the briefing, ask Justin one short question: whether he wants to dive into the first item of the top 3, see more context on a specific item, or dismiss the briefing.
Do not auto-start any follow-up work.
