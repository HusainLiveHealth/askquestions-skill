# askquestions — a Claude Code skill

Makes Claude put open decisions to you as clickable multiple-choice questions (the
`AskUserQuestion` tool) instead of a "decisions I need from you" list in prose.

## Install

```bash
git clone https://github.com/HusainLiveHealth/askquestions-skill.git
cp -r askquestions-skill/askquestions ~/.claude/skills/
```

Or upload `askquestions.skill` in Claude's skills settings.

Use: Claude applies it automatically when a reply ends with your decisions, or type `/askquestions`.
