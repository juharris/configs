---
name: explain-ai-workflow
description: Use this skill when someone asks how the user's AI-assisted workflow works, where the skills live, or how the AI-generated messages and reviews are produced. Answers common questions about the setup.
---

# Explain AI Workflow

Follow `messaging-etiquette` when drafting or sending an explanation to colleagues.

## How It Works

The user gives an AI coding assistant a task, such as reviewing a pull request.
The assistant follows a skill, a Markdown file that describes how the user wants that task done.
Use the relevant skill to explain what happens next.

- [PR reviews](../review-pr/SKILL.md) leave new findings pending for the user to review and submit.
  A request to reply in a specific thread can authorize publishing that reply directly.
- [Slack messages](../messaging-etiquette/SKILL.md) can be saved as drafts for the user or sent on their request.
  The disclosure identifies AI authorship.
- When explaining a specific message, describe only the direction, review, and approval that the conversation or tool results establish.

## Where the Skills Live

Skills are Markdown files in Git repositories, symlinked into each assistant's skills directory, such as `~/.claude/skills/` for Claude Code.
Find the repositories when answering instead of from memory, because they change:

1. Resolve the symlinks in the skills directory to find each source repository.
2. Read each repository's URL with `git -C <repository> remote get-url origin`.
3. Read the `description` in each `SKILL.md` file's frontmatter to say what each skill does.

Mention every source repository when explaining the setup.
A setup often has two:

- A public repository of general-purpose instructions and skills that are not specific to any project.
  Its `ai/AGENTS.md` holds the user's personal instructions for every project, and its `ai/setup.sh` links that file into each AI tool's instruction path.
- An internal repository of organization-specific skills that layer additional guidelines on top of the general skills, such as the internal pull request provider and review guidelines for specific services.
  They are kept separate because that knowledge applies only inside the organization.

For installation details, refer to the [setup instructions](~/workspace/configs/ai/README.md) and [symlink targets](~/workspace/configs/ai/setup.sh).
For Slack integration questions, check which tools the current assistant has and which tool handled the action.
