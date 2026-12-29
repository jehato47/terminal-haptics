# Haptics for Claude, Git, iTerm

Feel what your terminal is doing through your MX Master 4.

| Alert | When | Feel |
|---|---|---|
| Claude finished | Claude Code finishes a reply | Completed |
| Claude needs you | Claude Code sends a notification, such as a permission request | Knock |
| Git commit / push / branch | The command succeeds in your terminal | Sharp tap / Square / Wave |
| Command finished / failed | A command that ran 10 seconds or longer ends | Happy / Angry alert |

An independent project, not made or endorsed by Logitech, Anthropic, iTerm2 or the Git project.

## Requirements

- macOS, an MX Master 4 and Logi Options+
- Claude Code for the Claude alerts
- zsh (the macOS default) in iTerm2 or another terminal for the git and command alerts

## Set up

Install the plugin in Logi Options+, then connect whichever parts you want.

**Claude Code** (run in a terminal, then restart Claude Code):

```bash
claude plugin marketplace add "$HOME/Library/Application Support/Logi/LogiPluginService/Plugins/TerminalHaptics/claude"
claude plugin install terminal-haptics@terminal-haptics
```

**Git and iTerm2** (add to `~/.zshrc`, then open a new tab):

```bash
source "$HOME/Library/Application Support/Logi/LogiPluginService/Plugins/TerminalHaptics/shell/terminal-haptics.zsh"
```

Git alerts cover git commands you type in that shell, not commits made by other apps.

## Turn alerts on or off

In Logi Options+, assign an action from **Alerts on/off** to a button or the Actions Ring. Use **Test alerts** to feel each one.

To change the 10-second limit, set `TERMINAL_HAPTICS_MIN_SECONDS` before the `source` line.

## Remove

Delete the `source` line, run `claude plugin uninstall terminal-haptics@terminal-haptics`, and uninstall the plugin in Logi Options+.

## Privacy

Nothing leaves your computer. The plugin listens on 127.0.0.1:41510 and receives only an alert name, never command text or prompts.

## Support

Report bugs or ask questions in [Issues](https://github.com/jehato47/terminal-haptics/issues).

Licensed under [MIT](LICENSE). See also the [EULA](EULA.md).
