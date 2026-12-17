---
name: create-commit-message
description: Write commit messages and PR titles using component tags, imperative titles, and commit attribution rules.
---

# Git Commit Messages

Clear Git commit messages and pull request titles are important to get the team's attention quickly and ensure the right people notice changes.
These guidelines are similar to and inspired by the Linux Kernel and Git project commit message guidelines.
Proper titles matter for the Git history, Slack notifications, and email notifications, where people often filter on tags in a title or email subject based on their interests.
There is more inspiration here: https://cbea.ms/git-commit/

Branch rules, such as never committing to the default branch, are in the Git section of the user's global instructions (`AGENTS.md`).

## Format

- Start with `[component]` tags for changes within a specific component or feature area.
- Use the imperative mood (command form): "Add", "Fix", "Remove", "Update", "Refactor", "Enable", "Disable".
- Keep titles under 120 characters.
- Do not hard-wrap lines in the commit message body.
  Let the terminal or UI handle wrapping.

Good titles:

- `[config][pulse] Set max num artifacts to 3`
- `[db][conversations] Add scenario column`

### Monorepo Title Tags

In a monorepo, derive the first `[tag]` from the zone or project directory, not only from the component within it.
Use the parent or ancestor folder name that identifies the project within the monorepo.

- Good: `[agent-server][config] Add ...`
- Bad: `[config] Add ...`, because it does not say which project in the monorepo changed.

Determine the project from the repository-relative paths in the diff being described.
For a commit, use the changes going into that commit.
For a PR title, use the full PR diff.
Use the most specific folder that identifies the project, typically the last segment of the zone path.
In repos such as the optify monorepo, the first tag is typically the coding language when only one language changed, which sometimes requires looking at the parent's parent folder.

## Attribution

Attribution is agent-specific.

- When running as Claude Code, append the `attribution.commit` text from the user's `~/.claude/settings.json` to the end of the commit message body.
  Claude Code usually supplies that text in its own instructions, so read the file only when it did not.
- When running as Codex, do not read `~/.claude/settings.json` for attribution.
  If Codex's generated commit flow adds commit attribution through `commit_attribution` and `[features].codex_git_commit` in `~/.codex/config.toml`, let Codex add the `Co-authored-by:` trailer.
  Otherwise, append this trailer to the end of the commit message body:

```
Co-authored-by: Codex <noreply@openai.com>
```
