[Home](Home) / Automatic Updates

## Application

- Desktop app → **About → Check updates**.
- Browser extension → **Settings → About → Application update**. Check for updates, then select **Apply update**. Reopen settings when finished.

[Custom Edition](Arguments#custom-edition) disables app self-update.

## Tools

**Automatically update yt-dlp** covers both `yt-dlp` and `gallery-dl` (experimental).

Only app-managed copies update automatically. External copies require manual updates.

Checks run after use, through the proxy set in **Advanced → Network & Access**. No checks while idle.

### yt-dlp

| Result | Minimum check interval |
| --- | --- |
| Success | 24 hours |
| Extraction failed | 1 hour |

### gallery-dl

Checks after use. Normally once per 24 hours. Installs newer stable releases from Codeberg in the background.
