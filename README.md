# bex plugin for Claude Code

Deploy, debug, and monitor applications on [bex](https://bex.co) from Claude Code, as Render's plugin does for Render. Installing it gives Claude Code:

- the 21 `bex-*` skills (`bex:bex-deploy`, `bex:bex-debug`, `bex:bex-monitor`, …), the same ones `bex skills install` installs;
- the `bex-assistant` agent;
- the `/deploy-to-bex` and `/check-bex-status` commands;
- a hook that, after Claude edits a `render.yaml`, suggests validating it with `bex blueprints validate` (it never runs the CLI itself);
- bex's MCP server `bex` at `https://api.bex.co/mcp`, which signs you in through Claude Code's own OAuth on first use (`/mcp`) with the public client ID `claude`, as Render's plugin does: no API key to configure, and bex's consent page asks you to approve Claude.

## Install

In Claude Code:

```text
/plugin marketplace add bex-co/bex-plugin-claude-code
/plugin install bex@bex-plugins
```

Or from a shell:

```sh
claude plugin marketplace add bex-co/bex-plugin-claude-code
claude plugin install bex@bex-plugins
```

If you already added `bex-plugins` from `bex-co/bex`, run `claude plugin marketplace remove bex-plugins` first, which also uninstalls the plugin: Claude Code keeps one source per marketplace name.

## Requirements

The `bex blueprints validate` suggestion needs the bex CLI (https://bex.co/docs/cli#install-bex) and `bex login`. The hook needs `jq`; without it, it stays silent.

## Maintainers

This plugin is generated from [`plugins/claude-code/bex`](https://github.com/bex-co/bex/tree/main/plugins/claude-code/bex) in bex's repository, where its tests run. Open issues and pull requests there.
