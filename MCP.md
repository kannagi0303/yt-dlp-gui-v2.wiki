[Home](Home) / MCP

`yt-dlp-gui.exe` and `yt-dlp-host.exe` provide identical MCP tools. Choose one.

## Local server

Add a local MCP server in your AI client. Use the full path to your executable.

| Setting | Example |
| --- | --- |
| Name | `yt-dlp-gui` |
| Transport | `stdio` |
| Command | `D:\Tools\yt-dlp-gui\yt-dlp-gui.exe` |
| Arguments | `--mcp` |

Client starts the server in the background. No desktop window, browser extension or Native Messaging registration required.

### Codex

Copy this [example](https://raw.githubusercontent.com/wiki/kannagi0303/yt-dlp-gui-v2/examples/codex-mcp.toml) into [config.toml](https://developers.openai.com/codex/mcp/). Replace the path.

```toml
[mcp_servers.yt-dlp-gui]
command = 'D:\Tools\yt-dlp-gui\yt-dlp-gui.exe'
args = ["--mcp"]
```

For `yt-dlp-host.exe`, change only this line.

```toml
command = 'D:\Tools\yt-dlp-gui\yt-dlp-host.exe'
```

## Example requests

Try these in the same conversation.

1. Show my download folder and installed tools.
2. List formats and subtitle languages for https://youtu.be/yWKyrK7YpcA without downloading.
3. Save the best video up to 1080p with audio to my desktop. Show the file path.

### Troubleshooting

- Check failed downloads from the last 24 hours. What went wrong?
- Trace the last failed download step by step.
- Show errors the app recovered from, even if the download finished.

## Behavior

- **Settings** — Uses [settings and tools](Settings#shared-settings) from the executable's folder.
- **Analysis** — One media URL or gallery post per request. No playlist expansion. Reuse results within the same connection.
- **Downloads** — [Output folder](Files-and-Cache#output-folder) by default. Desktop applies to one task only. Existing files preserved.
- **Queue** — One media task at a time per connection. A wait timeout leaves the task running.
- **Disconnect** — Cancels unfinished tasks. Task IDs expire. Saved files remain.
- **History** — Earlier failures remain available while local logs are retained.
