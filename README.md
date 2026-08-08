# claude-

This repository is configured to use the [learn-claude](https://github.com/maludb/learn-claude) Claude Code plugin — a study coach for the Claude Certified Architect - Foundations (CCA-F) exam.

## Plugin setup

`.claude/settings.json` registers the `learn-claude` marketplace and enables the `learn-claude` plugin for this project. When you open this repository with Claude Code and trust the folder, you'll be prompted to install the marketplace; after that the plugin is enabled automatically.

If you prefer to install it manually instead:

```
/plugin marketplace add maludb/learn-claude
/plugin install learn-claude@learn-claude
```

Once installed, three skills are available:

| Skill | Slash command | What it does |
|---|---|---|
| Quiz | `/learn-claude:quiz [topic]` | Teaches one topic, then drills 5 exam-style questions |
| Progress | `/learn-claude:progress` | Readiness report: coverage, per-domain accuracy, what to study next |
| Mock exam | `/learn-claude:mock-exam [count]` | 60-question timed simulation |
