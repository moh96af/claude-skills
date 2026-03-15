# Claude Code Skills

A collection of reusable skills for [Claude Code](https://claude.com/claude-code).

## Available Skills

| Skill | Description | Install |
|-------|-------------|---------|
| [investigate-incident](./investigate-incident/) | Investigate production incidents using local git history and Sentry | `npx skills@latest add moh96af/claude-skills@investigate-incident -g -y` |
| [reviewing-prs](./reviewing-prs/) | Review PRs — analyzes git diff, identifies bugs/performance/security issues, drafts review comments | `npx skills@latest add moh96af/claude-skills@reviewing-prs -g -y` |
| [check-pr-comments](./check-pr-comments/) | Check if a PR author resolved your review comments on Bitbucket/GitHub | `npx skills@latest add moh96af/claude-skills@check-pr-comments -g -y` |

## Install All Skills

```bash
npx skills@latest add moh96af/claude-skills -g -y
```

## Install Individual Skill

```bash
npx skills@latest add moh96af/claude-skills@<skill-name> -g -y
```

## License

MIT
