---
name: create-pull-request
description: Create a draft pull request, select reviewers, or update an open PR's title and description after a push.
---

# Pull Requests

Follow the Companion Skills section of `AGENTS.md` for `<organization>-create-pull-request` when applicable.

When asked to make a pull request, first check the current branch and the staged changes.
Follow the staging and branch rules in the Git section of the user's global instructions (`AGENTS.md`).
Use the /create-commit-message skill for the commit message and for the pull request title.

## Creating Pull Requests

Always make the pull request as a draft.

When the user explicitly asks to make, create, open, submit, or write a pull request, treat that request as authorization to create it.
Do not ask the user to review or approve the pull request title or description before creating it.
This instruction overrides repository-local or other skill steps that require draft review before pull request creation.
Ask for clarification only when a material ambiguity cannot be resolved from the request, diff, or repository instructions.

For a request limited to drafting a title or description in chat, return the proposed text there.

### Fast Path for Already-Pushed Branches

When the user says the branch and commit are already pushed, do not troubleshoot builds, dependency installation, or unrelated project setup unless PR creation itself fails or the user asks.
Use this focused sequence:

1. Verify the current branch and working tree with `git status --short --branch`.
2. Compare `git rev-parse HEAD` with the SHA from `git ls-remote origin refs/heads/<branch>` when using `origin`.
   Resolve any mismatch before describing the remote changes.
3. Check for an existing PR with `gh pr list --head <branch> --json number,title,url,baseRefName,headRepositoryOwner,headRepository,headRefOid`.
   Reuse a matching open PR for the same head repository, branch, and base.
4. Read the full diff against the current target branch, for example `git diff origin/<base>...HEAD` with an up-to-date base ref.
5. Follow the description and reviewer steps below, skipping the push and any completed steps.

## Pull Request Description

If the repository has a pull request template, always use it and fill in the details.
Read `<repo_root>/.github/pull_request_template.md` directly, where `<repo_root>` comes from `git rev-parse --show-toplevel`.
If that file does not exist, read the files directly under `<repo_root>/.github/PULL_REQUEST_TEMPLATE/`.
Read those exact paths instead of searching with glob patterns, which can silently miss exact filenames, and do not enumerate the whole `.github` directory.

Always summarize what was done and why it was done.
Write the description for a reader who has not seen the code or the conversation.
Load and follow the `explain-and-teach` skill to explain why the change is necessary.
Say what each thing that the description names does, in the sentence that first names it, and say how the things relate to each other.
Show the change in a diagram before explaining it in words, as [Diagrams](#diagrams) describes.
Keep the text short: nobody wants to read a wall of text.
Do not hard-wrap lines in the PR description, because GitHub renders Markdown and handles wrapping.

Do not include Tophatting, Test plan, Validation, or similar sections when they only repeat checks that CI runs.
Never instruct reviewers to run tests, typechecking, linting, or other automated CI checks.
Include manual verification only when it covers behavior that CI cannot exercise; otherwise omit the verification section entirely.

### Diagrams

Include at least one Mermaid diagram (a `mermaid` code fence) in every description.
Readers skim a description, and a diagram shows in seconds what paragraphs take minutes to say.
Leave the diagram out only when the change has nothing to draw, such as a typo fix or a version bump.
A table of files does not replace a diagram.

Draw what the reader needs in order to follow the change:

- The path that a request, a job, or a person takes before the change and after it.
- The order of events that leads to a bug, as a sequence diagram.
- Where the changed parts sit, and which of them the pull request touches.
- A timeline, when the order in which things happened explains the change.

Put each diagram right after the sentence that it explains, and before details such as a table of files.
Draw one idea in each diagram, and prefer two small diagrams to one large diagram.
Keep each label to a few plain words.
Quote a label that has punctuation, which Mermaid can otherwise read as syntax.
Parse each diagram when a Mermaid package is at hand, so that a syntax error does not reach the reader.

## Requesting Reviews

Never guess a person's GitHub handle, because handles are almost never derivable from a person's name.
GitHub handles can be found in the Git history, and most people set their names in their GitHub profile.
For Shopify repos, the company's internal Vault tools can find a person by their email or name; read the GitHub field from the response before requesting a review with `gh pr edit --add-reviewer`.

Unless told otherwise, request reviews from up to 2 people using this evidence order:

1. People who last changed the exact lines in the PR diff.
2. People who last changed nearby lines in the same file or same config section when exact-line authors are unavailable or are the PR author.
3. People who reviewed the PRs that introduced those exact or nearby lines.

Use `git blame <base-branch> -L <start>,<end> -- <path>` on the base version of each changed file to identify exact-line and nearby-line authors.
Exclude the current PR author, bots, and duplicate handles from reviewer candidates.
When a blamed commit author has only a name or email, resolve the GitHub handle from evidence such as the blamed commit's GitHub author, the associated PR author, or internal Vault data.
Do not request a reviewer from a guessed handle.
Do not stop at file-level history when the PR only changes a few lines.
Use the changed line ranges from the diff and blame those lines first.

For review-history evidence, map the blamed commit to its PR, then read that PR's reviews.
For GitHub, `gh api repos/<owner>/<repo>/commits/<sha>/pulls` can map a commit to associated PRs, and `gh pr view <number> --json author,reviews,reviewRequests,commits` can show the PR author and reviewers.
Prefer human approvals or substantive human review comments over bots, codeowner teams, or self-reviews.
If the associated-PR API is unavailable, search PRs by the blamed commit title, branch, or relevant file/config names and say which searches failed before falling back.

After creating the PR, read `gh pr view <number> --json reviewRequests,reviews,author`.
GitHub may automatically request code owners or teams after PR creation.
Keep those requests, but still add the evidence-based reviewers from the order above unless they are already requested.

## Submitting

Push the branch before creating the PR, using `git push -u origin <branch-name>` by default.
Check for a matching open PR before creating one, including after an interrupted attempt.
For GitHub, save the Markdown to a temporary file and pass `--title` and `--body-file` to `gh pr create --draft`.

### Opening the Finished Pull Request

After the PR has been created, the title and description are set or updated, and reviewers have been requested, open the PR in the user's browser before the final chat response.
For GitHub PRs, use `gh pr view <number-or-url> --repo <owner>/<repo> --web`.
If browser-opening requires approval in the current environment, request approval for that final handoff step.
Do not open the PR early, because the user should land on the finished PR with the final description and reviewer requests already in place.

## Keeping the PR Description in Sync After Follow-Up Commits

After pushing changes to an open PR, use the provider's published state.

1. Read `gh pr view <url> --json title,body,headRefOid` and verify that the head matches the push.
2. Compare the current title, summary, diagrams, and verification steps with `gh pr diff <url>`, or `gh pr diff <url> --name-only` for the file list.
   `gh pr diff` has no `--stat` flag.
3. Preserve edits made on the provider and update only stale content with `gh pr edit <url>`.
   Use `--body-file` for a revised description and `--title` for a revised title.
4. Read back the updated PR to verify the changes.

## Reporting Back to the User

This is about the chat reply to the user, not the PR body.

- Link the pull request with its full title, as the user's global instructions require for every reference.
- Name each requested reviewer and the evidence category that selected them, such as "authored the changed lines" or "approved the PR that introduced these lines", so the selection is auditable.
- Say what was skipped or blocked, such as a reviewer whose handle could not be verified, with the exact blocker.
