# Claude Code Skills

A collection of reusable skills for [Claude Code](https://claude.com/claude-code).

## Available Skills

### [investigate-incident](./investigate-incident/)

Investigate production incidents by checking local git history and Sentry errors. Identifies code deployments that correlate with reported issues.

**What it does:**
- Parses incident details (time, endpoint, symptom) from your message
- Checks git commits on the production branch around the incident time
- Inspects diffs of suspicious commits (merge commits, reverts)
- Optionally queries Sentry for error spikes
- Reports root cause, timeline, affected files, and suggested actions

**Install:**
```bash
npx skills@latest add moh96af/claude-skills@investigate-incident -g -y
```

**Configure** — add to your project's `CLAUDE.md`:
```markdown
## Incident Investigation Config
- Local repo: /path/to/your/repo
- Production branch: stable
- Sentry org: your-org (optional)
- Sentry project: your-project (optional)
```

**Use:**
```
/investigate-incident the orders endpoint was slow at 11:24 AM March 11
```

## Install Any Skill

```bash
npx skills@latest add moh96af/claude-skills@<skill-name> -g -y
```

## License

MIT
