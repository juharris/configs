# AI Configuration

Personal configuration files for Claude Code and other AI tools.

## Contents

- `AGENTS.md`: Personal instructions loaded by AI tools in all projects.
  [setup.sh](setup.sh) lists each tool's destination, including [Claude Code's user instructions](https://code.claude.com/docs/en/memory).
- `code-review-guidelines.md`: Review criteria for the `/review-pr` skill, which `AGENTS.md` also points to for general coding guidelines.
- `javascript/code-guidelines.md`, `ruby/code-guidelines.md`, and `rust/code-guidelines.md`: Language-specific guidelines.
- `skills/`: Custom skills, one directory per skill with a `SKILL.md` and any supporting files it links to.
- `setup.sh`: Script to create the symlinks on a new machine.

## Setup on a New Machine

### 1. Clone or copy the repository

Keep both `ai/` and [blogs/](../blogs/README.md) under `~/workspace/configs/` so the links in `AGENTS.md` resolve.

### 2. Run the setup script

```bash
~/workspace/configs/ai/setup.sh
```

On Windows, run it from Git Bash with [Developer Mode](https://learn.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development) enabled, or from an elevated shell.
Git Bash copies files instead of linking them by default, so the script forces native Windows symlinks and stops if it cannot create them.
Re-running the script replaces copies that are identical to the files in this repository with symlinks.

### 3. Verify the setup

```bash
ls -la ~/.claude
```

## Usage

In any repository with Claude Code:

```
/review-pr 123
```

This will review PR #123 using your personal guidelines.

## Adding New Skills

1. Create a directory in `skills/` with the skill name.
2. Add a `SKILL.md` file with YAML frontmatter and instructions.
   Put long reference material in a separate file next to it and link to that file, so the skill stays short once it loads.
3. Run the setup steps from above.
   The skill will be available as `/<skill-name>` in Claude Code.
