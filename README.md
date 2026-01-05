# github-cli-agent-skills

Agent skills for GitHub CLI

## Overview

Single-source, reusable skills for GitHub CLI issue and pull request workflows. The `skills/` directory is the source of truth and is symlinked into `.github/skills -> ../skills`.

Each skill directory contains a `SKILL.md` that documents prerequisites and invocation.

## Quick start

1. Clone the repo:

   ```bash
   git clone git@github.com:dceoy/github-cli-agent-skills.git
   ```

2. Explore the GitHub CLI skills in `skills/` (symlinked via `.github/skills -> ../skills`).

3. Open a skill directory and read the `SKILL.md` to learn how to invoke it.

## Skills

All skills are located in `skills/` and symlinked into `.github/skills/`.

### GitHub CLI Issue Skills

- `gh-issue-list` - List and filter issues by state, author, labels, milestone
- `gh-issue-view` - View issue details, comments, and JSON fields
- `gh-issue-create` - Create issues with title, body, labels, assignees, projects
- `gh-issue-edit` - Edit issue metadata (title, body, labels, assignees)
- `gh-issue-close` - Close issues as completed or not planned
- `gh-issue-reopen` - Reopen closed issues with optional comment
- `gh-issue-comment` - Add, edit, or delete issue comments
- `gh-issue-develop` - Create or list branches linked to an issue

### GitHub CLI Pull Request Skills

- `gh-pr-list` - List and filter PRs by state, author, labels, search query
- `gh-pr-view` - View PR details, comments, and JSON fields
- `gh-pr-create` - Create PRs with title, body, reviewers, labels, projects
- `gh-pr-edit` - Edit PR metadata (title, body, labels, reviewers, assignees)
- `gh-pr-merge` - Merge PRs with merge, squash, or rebase strategies
- `gh-pr-close` - Close PRs without merging, optionally delete branch
- `gh-pr-ready` - Mark PR as ready for review or convert back to draft
- `gh-pr-review` - Submit reviews (approve, comment, request changes)
- `gh-pr-checks` - View CI/CD check status, watch until completion
- `gh-pr-diff` - View PR code changes, file list, or patch format
- `gh-pr-checkout` - Check out a PR locally for testing or review
- `gh-pr-comment` - Add, edit, or delete PR comments

## Structure

```
.
├── skills/                  # Shared skill directories (source of truth)
│   ├── gh-issue-*/          # GitHub issue skills
│   └── gh-pr-*/             # GitHub pull request skills
├── .github/
│   ├── skills -> ../skills
│   └── workflows/           # CI workflows (ci.yml)
├── AGENTS.md                # Agent repository guidelines
├── CLAUDE.md -> AGENTS.md   # Symlink for compatibility
├── README.md                # This file
└── LICENSE
```

## Prerequisites

Install and authenticate the required CLI tools before running skills:

- **GitHub CLI** - For `gh-*` skills
  - Install: <https://cli.github.com/>
  - Auth: `gh auth login`

## Usage notes

- Skills do not always auto-run; invoke the documented `gh` command or ask for the skill explicitly.
- If a skill fails, open its `SKILL.md` and verify prerequisites and command syntax.

## Troubleshooting

**Skill not found**

- Confirm the skill directory exists in the expected runtime location
- Check that skill name matches exactly (case-sensitive)
- Verify the `SKILL.md` documentation is present

**CLI not in PATH**

- Ensure the tool is installed and accessible: `which <tool-name>`
- Add the tool's bin directory to your shell PATH
- Restart your terminal after installation

**Authentication errors**

- Re-run `gh auth login` and ensure GitHub authentication succeeds

**Symlink issues**

- Skill directories are shared from `skills/` via symlinks (`.github/skills`)
- If broken, recreate the symlink or ensure `skills/` exists
- On Windows, ensure symlink support is enabled

## Contributing

See [AGENTS.md](./AGENTS.md) for repository guidelines.

## License

See [LICENSE](./LICENSE) for details.
