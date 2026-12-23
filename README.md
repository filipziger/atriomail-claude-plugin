# Atriomail plugins for Claude

This repository is a Claude plugin marketplace with one plugin, **atriomail**: the Atriomail
connector plus skills for setting up clients, fixing DNS, tracing missing email and protecting
domains against forged email. See [plugins/atriomail/README.md](plugins/atriomail/README.md).

## Install in Claude Code

```
/plugin marketplace add filipziger/atriomail-claude-plugin
/plugin install atriomail@atriomail
```

In the Claude desktop app or claude.ai: open **Customize, Plugins**, choose **Add marketplace**
and enter `filipziger/atriomail-claude-plugin`.

Then run `/mcp`, choose **atriomail** and sign in with your Atriomail account.
