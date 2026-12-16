---
name: create-pull-request
description: Create pull requests using personal guidelines. Use this skill to get instructions on how to create pull requests and what to include in the pull request description.
allowed-tools: Read, Grep
---

# Pull Requests

Before choosing a remote or pull-request command, load the applicable installed organization or provider companion skill for this workflow, such as `<organization>-create-pull-request`.
Apply its provider discovery, commands, and links to the resources it covers; GitHub examples below apply only to GitHub resources.
Keep this skill's draft, description, and reviewer-selection requirements.
If a companion already loaded this skill, continue the combined workflow without reloading either skill or repeating completed steps.

When asked to make a pull request, first check the current branch and the staged changes.
Follow the branch rules in the Git section of the user's global instructions (`AGENTS.md`): never commit to the default branch, and create a `jus/` branch in shared repositories.
Use the /create-commit-message skill for the commit message and for the pull request title.

## Creating Pull Requests

Always make the pull request as a draft.

When the user explicitly asks to make, create, open, submit, or write a pull request, treat that request as authorization to create it.
Do not ask the user to review or approve the pull request title or description before creating it.
This instruction overrides repository-local or other skill steps that require draft review before pull request creation.
Ask for clarification only when a material ambiguity cannot be resolved from the request, diff, or repository instructions.

Push the branch before creating the pull request.

### Fast Path for Already-Pushed Branches

When the user says the branch and commit are already pushed, do not troubleshoot builds, dependency installation, or unrelated project setup unless PR creation itself fails or the user asks.
Use this focused sequence:

1. Verify the current branch and working tree with `git status --short --branch`.
2. Verify the branch exists remotely with `git ls-remote --heads origin <branch>`.
3. Check for an existing PR with `gh pr list --head <branch> --json number,title,url,state`.
4. Read the local diff with `git diff origin/<base>...HEAD --stat` and `git diff origin/<base>...HEAD --name-only`.
5. Create the draft PR.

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

Use `git push -u origin <branch-name>` and `gh pr create --draft` by default.
When using `gh pr create`, provide the PR title and body from this skill instead of relying only on `--fill`.

### Opening the Finished Pull Request

After the PR has been created, the title and description are set or updated, and reviewers have been requested, open the PR in the user's browser before the final chat response.
For GitHub PRs, use `gh pr view <number-or-url> --repo <owner>/<repo> --web`.
If browser-opening requires approval in the current environment, request approval for that final handoff step.
Do not open the PR early, because the user should land on the finished PR with the final description and reviewer requests already in place.

## Keeping the PR Description in Sync After Follow-Up Commits

After any additional commit or push to an already-open PR (review feedback, squashes, reverts, amends, etc.), always:

1. Re-fetch the current PR body with `gh pr view <number> --repo <owner>/<repo> --json body -q .body` so you see what is actually on GitHub, because people often edit the description there after the first draft.
2. Re-read the PR's current diff so the description describes the code that now exists, not what existed at initial submission.
   Use `git diff origin/<base>...HEAD --stat` for a local summary.
   Use `gh pr diff <number> --repo <owner>/<repo>` for the GitHub PR diff.
   Use `gh pr diff <number> --repo <owner>/<repo> --name-only` for the GitHub PR file list.
   Do not pass `--stat` to `gh pr diff`.
3. If the summary or any verification section no longer matches the diff (a feature was reverted, scope shrunk, new files were added, etc.), update the PR body with `gh pr edit <number> --repo <owner>/<repo> --body "..."`.
4. If the PR title no longer describes the diff, update it with `--title` in the same `gh pr edit` call.

## Reporting Back to the User

This is about the chat reply to the user, not the PR body.

- Link the pull request with its full title, as the user's global instructions require for every reference.
- Name each requested reviewer and the evidence category that selected them, such as "authored the changed lines" or "approved the PR that introduced these lines", so the selection is auditable.
- Say what was skipped or blocked, such as a reviewer whose handle could not be verified, with the exact blocker.
