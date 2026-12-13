# my-claude-agents

Personal Claude Code agents packaged as a plugin marketplace.

## Install on another machine

```
/plugin marketplace add <github-user>/my-claude-agents
/plugin install my-agents@my-claude-agents
```

## Update

Edit files in `plugins/my-agents/agents/`, bump `version` in both JSON files, push, then on each machine:

```
/plugin marketplace update my-claude-agents
```

Note: voice-forge, slide-maker, promo-scribe and python-pro refer to scripts in `~/.claude/tools/` and `~/.claude/slide-video-playbook.md`, which are not part of this plugin.