[Home](Home) / Getting Started

## [Latest release](https://github.com/kannagi0303/yt-dlp-gui-v2/releases/latest)

| Use | Files |
| --- | --- |
| Desktop app | `yt-dlp-gui.exe` |
| Browser extension only | `yt-dlp-host.exe` + `extension.zip` |
| Desktop app + browser extension | `yt-dlp-gui.exe` + `extension.zip` |
| [MCP](MCP) | `yt-dlp-gui.exe` or `yt-dlp-host.exe` |

## yt-dlp-gui.exe and yt-dlp-host.exe

Same download features for the browser extension. Register either executable.

- `yt-dlp-gui.exe` — Desktop app with browser integration.
- `yt-dlp-host.exe` — Standalone. Manage settings and tools directly in the extension.

Same folder → shared settings, tools and cache.

## Desktop app

Save `yt-dlp-gui.exe` in a folder. Double-click to run.

Open the title bar menu (⌄) to switch modes.

<img src="./images/setup-menu.png" width="179" alt="Title bar menu with three modes, Advanced, Options, About and Log">

- **Origin Mode** — Analyze one link and choose [video and audio formats](Video-and-Audio).
- **Standard Mode** — Queue links for batch downloads.
- **Audio Mode** — [Play music](Music-Player) or save audio.

## Browser extension

Chrome, Brave and Edge. No Firefox support.

### Registration

Choose one.

- `yt-dlp-host.exe` — Run from its permanent folder. Select **Register yt-dlp-host.exe** → **Enter**.
- `yt-dlp-gui.exe` — Enable **Options → Browser extension → Native Messaging**.

<img src="./images/setup-extension.png" width="518" alt="Native Messaging enabled for Chrome, Brave and Edge in the desktop app">

### Load extension

1. Extract `extension.zip` to a permanent folder.
2. Chrome or Brave → `chrome://extensions`. Edge → `edge://extensions`.
3. Enable **Developer mode** → **Load unpacked**.
4. Select the folder containing `manifest.json`.

### Moving files

- Moved `yt-dlp-host.exe` → [register again](#registration).
- Moved extension folder → [load again](#load-extension).
- Switching to `yt-dlp-gui.exe` → **Options → Browser extension → Use desktop app**.

## Report a problem

[Issues](https://github.com/kannagi0303/yt-dlp-gui-v2/issues) — Include executable name and version, yt-dlp version, steps, error message and a public example URL if available.

- Display issues — Windows version, resolution and scaling.
- Startup issues — [Startup diagnostics](Arguments#startup-diagnostics).
- Browser extension — **Settings → About → Export diagnostics** saves an operation log as JSON.
- Command log — Enable **Options → Tabs → Show log**. Open **Log** from the title bar menu.

Remove cookies, tokens, private links and personal paths before sharing.

[Discussions](https://github.com/kannagi0303/yt-dlp-gui-v2/discussions) — English, Chinese or Japanese.
