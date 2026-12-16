---
name: review-pr
description: Review pull requests using personal guidelines
argument-hint: "[pr-number]"
---

# Pull Request Review

Review PR #$0.
Read `~/workspace/configs/ai/code-review-guidelines.md` first; it holds the review criteria, and this skill holds the procedure.

Before fetching or reviewing a pull request, load the applicable installed organization or provider companion skill for this workflow, such as `<organization>-review-pr`.
Apply its provider discovery, commands, and links to the resources it covers; GitHub examples below apply only to GitHub resources.
Keep this skill's review criteria and pending-feedback policy.
If a companion already loaded this skill, continue the combined workflow without reloading either skill or repeating completed steps.

Load the `messaging-etiquette` skill before writing any comment.
It owns the AI disclosure prefix for GitHub comments, including the variant for a comment that Justin directly influenced from the chat.

## Steps

1. Fetch the PR with `gh pr view $0` and `gh pr diff $0`.
2. Read the existing conversation: `gh pr view $0 --comments` for PR comments and reviews, and the GitHub API for inline review comments.
   Treat comments authored by Justin Harris that explicitly ask his AI to add detail or explain something, for example "My AI will explain why.", as high-priority review work.
   Address those threads before creating new comments, following [Replies to Existing Review Threads](#replies-to-existing-review-threads).
3. Resolve each existing thread whose feedback is done, following [Resolving Done Threads](#resolving-done-threads).
4. Review the diff against the guidelines.
5. Post findings as comments on specific lines, or on a file when no line fits, and never as a comment on the pull request itself.
   Reply in an existing relevant thread instead of starting a new thread in a file.
6. In the final response, link the reviewed PR with its full title so Justin can open it quickly.

## Replies to Existing Review Threads

When feedback elaborates on an existing comment or addresses the same concern, reply in that existing thread.
A new comment on the same file and line is still a new thread.
Never create a duplicate thread to preserve pending state or work around a provider limitation.

When Justin asks to reply to, elaborate on, add detail to, or explain a specific existing comment, that request authorizes that targeted reply.
Prefer a pending reply when the provider supports it.
If a pending reply cannot be attached to that existing thread, publish the requested reply there without asking again, unless Justin explicitly required draft-only feedback.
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
- The applicable companion skill does not reserve the thread, such as the threads of an automated reviewer that Justin handles himself.

Leave a thread open when the feedback is partly done, was declined, or cannot be verified.
Resolving needs no reply.

## Posting Inline Comments via GitHub API

Write the full JSON payload to a temp file and submit it with `--input`.
Passing `--field 'comments=[...]'` makes `gh api` send the JSON array as a string, which returns a 422 error.

Keep new review findings pending (draft) by default, because Justin reviews and submits those comments himself.
Targeted replies follow [Replies to Existing Review Threads](#replies-to-existing-review-threads); do not submit an entire pending review to publish one reply.
To create a pending review, omit the `event` field entirely from the payload.
Any `event` value, such as `COMMENT`, `APPROVE`, or `REQUEST_CHANGES`, submits the review immediately.

When targeting specific lines, use `line` + `side` instead of `position`.
`position` counts every line from the `@@` hunk header and is error-prone, while `line` uses the actual file line number.

- `side: "RIGHT"` targets a line in the new version of the file.
- `side: "LEFT"` targets a line in the old version of the file.
- `line` is the actual line number in the file, confirmed as [Verifying Line Numbers](#verifying-line-numbers) describes.

Example payload and submission (no `event` field, so the review stays pending):

```bash
cat > /tmp/pr-review.json << 'ENDJSON'
{
  "comments": [
    {
      "path": "path/to/file.ts",
      "line": 435,
      "side": "RIGHT",
      "body": "🤖 *This comment was written by AI on behalf of Justin Harris.*\n\n..."
    }
  ]
}
ENDJSON
gh api repos/OWNER/REPO/pulls/NUMBER/reviews --input /tmp/pr-review.json
```

Verify that the response includes `"state":"PENDING"`.
If it shows `"state":"COMMENTED"` or similar, the review was submitted; check that no `event` field was present in the payload.

Use a heredoc with a quoted delimiter, such as `'ENDJSON'`, to prevent shell interpolation of `$`, `#`, and backticks inside comment bodies.

### Verifying Line Numbers

Never guess line numbers from the diff output or mental arithmetic.
The `gh pr diff` output includes diff headers and `+`/`-` prefixes that make it easy to miscount.

Before posting a new anchored comment, export the PR file to `/tmp` and read it to find the line.
Replies inherit the existing thread's anchor; verify the parent or thread ID instead of creating a new anchor.

Never use `git checkout` to pull PR files into the working tree.
Use `git show` to export to `/tmp`:

```bash
git fetch origin <commit-sha> && git show <commit-sha>:<file-path> > /tmp/pr-<filename>
```

Then read `/tmp/pr-<filename>` to see the actual line numbers, and use the exact line for the comment.

Before submitting the review JSON, print each new line-level comment's `line` value and the code expected at that line to confirm they match.

## Pull Request Titles

Pull request titles must be concise and describe what was changed.
An example of a vague title: "small quality of life improvement for dev tools".
If a title is too vague or short, or does not clearly name a surface area with one or more `[component]` tags or a `component:` prefix, change the title following the /create-commit-message skill.
When you change the title, comment on the first file in the pull request to politely say why the title was changed and why clear titles are important, as the /create-commit-message skill explains.
Share https://github.com/juharris/configs/blob/main/ai/skills/create-commit-message/SKILL.md and https://www.linkedin.com/posts/justindharris_git-style-share-commit-title-guidelines-activity-7302130993946140673-xCaQ to help them learn more.
