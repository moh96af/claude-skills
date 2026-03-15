# Claude Code Skills

A collection of reusable skills for [Claude Code](https://claude.com/claude-code).

## Available Skills

| Skill | Description | Install |
|-------|-------------|---------|
| [investigate-incident](./investigate-incident/) | Investigate production incidents using local git history and Sentry | `npx skills add moh96af/claude-skills@investigate-incident` |

## Usage

Install any skill with:

```bash
npx skills add moh96af/claude-skills@<skill-name>
```

Then use it in Claude Code:

```
/investigate-incident the orders endpoint was slow at 11:24 AM March 11
```

## License

MIT
