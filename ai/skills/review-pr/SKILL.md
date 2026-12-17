---
name: review-pr
description: Review a pull request by number or URL, check existing threads, and prepare pending inline feedback.
argument-hint: "[pr-number-or-url]"
---

# Pull Request Review

Identify the PR by number or URL from the request.
Use the URL when the target repository differs from the working directory.
Read `~/workspace/configs/ai/code-review-guidelines.md` for the review criteria.
For a read-only or chat-only review, report findings and proposed actions in chat and skip all provider writes.

Follow the Companion Skills section of `AGENTS.md` for `<organization>-review-pr` when applicable.

Load the `messaging-etiquette` skill before writing any comment.
Use its disclosure rules for both new findings and replies.

## Steps

1. Fetch the PR with `gh pr view <pr> --json title,body,url,author,baseRefOid,headRefOid` and `gh pr diff <pr>`.
   Before writing feedback or resolving threads, recheck the head and base and revisit affected findings if either changed.
2. Read `gh pr view <pr> --comments` for PR comments and reviews, and page through the provider's review threads and replies, including pending feedback.
   Treat comments that the user authored and that explicitly ask their AI to add detail or explain something, for example "My AI will explain why.", as high-priority review work.
   Address those threads before creating new comments, following [Replies to Existing Review Threads](#replies-to-existing-review-threads).
3. Resolve each existing thread whose feedback is done, following [Resolving Done Threads](#resolving-done-threads).
4. Review the diff against the guidelines.
5. Keep new findings pending on specific lines, or on a file when no line fits.
   Reply in an existing relevant thread instead of starting a new thread in a file.
6. In the final response, link the reviewed PR with its full title so the user can open it quickly.

## Replies to Existing Review Threads

When feedback elaborates on an existing comment or addresses the same concern, reply in that existing thread.
A new comment on the same file and line is still a new thread.
Never create a duplicate thread to preserve pending state or work around a provider limitation.

When the user asks to reply to, elaborate on, add detail to, or explain a specific existing comment, that request authorizes that targeted reply.
Prefer a pending reply when the provider supports it.
If a pending reply cannot be attached to that existing thread, publish the requested reply there without asking again, unless the user explicitly required draft-only feedback.
This targeted-reply exception takes precedence over the default of keeping feedback pending; it does not authorize submitting an entire review or publishing unrelated draft comments.
For explicit draft-only requests, or when publication is not otherwise authorized, keep the proposed reply in chat and explain the limitation instead of starting a new thread.

Identify the existing root comment or thread ID before writing, then verify the returned reply references that same parent or thread.
If a duplicate was already created, preserve its content, correct the placement within the authorized scope, and remove only that duplicate.

## Resolving Done Threads

A review covers the existing threads as well as new findings.
Resolve open threads whose feedback is already done.
A request to review a pull request authorizes these resolutions; they are not held as pending feedback.

Read every unresolved review thread, including the outdated ones, from any reviewer.
Resolve a thread only when all of these hold:

- The code at the reviewed head commit does what the feedback asked.
  Verify it in the file exported at that commit, as in [Verifying Line Numbers](#verifying-line-numbers).
  A reply that says "done", or a thread that the provider marks outdated, is not evidence.
- The thread holds no question or disagreement that still waits for an answer.
- The applicable companion skill does not reserve the thread, such as the threads of an automated reviewer that the user handles themselves.

Leave a thread open when the feedback is partly done, was declined, or cannot be verified.
Resolving needs no reply.

## Posting Inline Comments via GitHub API

Check the user's existing pending review before adding findings, especially after an interrupted request.
Preserve their drafts and skip findings already recorded.
If the provider cannot add feedback while keeping it pending, return the remaining findings in chat.

For a new review, set `commit_id` to the reviewed head SHA and omit `event` to keep it pending.
Any `event` value, such as `COMMENT`, `APPROVE`, or `REQUEST_CHANGES`, submits the review immediately.
Write the full JSON payload to a unique temporary file and submit it with `--input`.
Passing `--field 'comments=[...]'` makes `gh api` send the JSON array as a string, which returns a 422 error.

When targeting specific lines, use `line` + `side` instead of `position`.
`position` counts every line from the `@@` hunk header and is error-prone, while `line` uses the actual file line number.

- `side: "RIGHT"` targets a line in the new version of the file.
- `side: "LEFT"` targets a line in the old version of the file.
- `line` is the actual line number in the file, confirmed as [Verifying Line Numbers](#verifying-line-numbers) describes.

Example payload and submission (no `event` field, so the review stays pending):

```bash
review_payload=$(mktemp)
cat > "$review_payload" << 'ENDJSON'
{
  "commit_id": "<reviewed-head-sha>",
  "comments": [
    {
      "path": "path/to/file.ts",
      "line": 435,
      "side": "RIGHT",
      "body": "<disclosure from messaging-etiquette>\n\n<finding>"
    }
  ]
}
ENDJSON
gh api repos/OWNER/REPO/pulls/NUMBER/reviews --method POST --input "$review_payload"
```

Verify that the response includes `"state":"PENDING"` and the expected commit.
If the review was submitted, stop and tell the user what became public.

Use a heredoc with a quoted delimiter, such as `'ENDJSON'`, to prevent shell interpolation of `$`, `#`, and backticks inside comment bodies.

### Verifying Line Numbers

Never guess line numbers from the diff output or mental arithmetic.
The `gh pr diff` output includes diff headers and `+`/`-` prefixes that make it easy to miscount.

For a new line comment, read the file with line numbers at the exact revision shown on that side of the diff.
Use the reviewed head for additions and context, and the old revision and original path for deletions or renames on the left.
Export the file with `git show <commit-sha>:<file-path>` to a unique temporary file or use the provider's file API.
Keep the working tree intact: never `git checkout` PR files into it.
For replies, verify the existing parent or thread ID.

Before submitting the review JSON, print each new line-level comment's `line` value and the code expected at that line to confirm they match.

## Pull Request Titles

Pull request titles must be concise and describe what was changed.
An example of a vague title: "small quality of life improvement for dev tools".
If a title is too vague or short, or does not clearly name a surface area with one or more `[component]` tags or a `component:` prefix, change the title following the /create-commit-message skill.
When you change the title, comment on the first file in the pull request to politely say why the title was changed and why clear titles are important, as the /create-commit-message skill explains.
Share https://github.com/juharris/configs/blob/main/ai/skills/create-commit-message/SKILL.md and https://www.linkedin.com/posts/justindharris_git-style-share-commit-title-guidelines-activity-7302130993946140673-xCaQ to help them learn more.
