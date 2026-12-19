[Home](Home) / Settings

[Tools](#tools) · [Use Configuration](Use-Configuration) · [Links](#links-and-playlists) · [Cookies](#cookies) · [Reset](#reset-settings)

## Shared settings

Same folder → `yt-dlp-gui.exe` and `yt-dlp-host.exe` sync settings via `yt-dlp-gui.yaml`.

## Tools

Auto-detection order

`./tools/<tool>/` → `./` → subfolders (up to 4 levels) → system `PATH`

`./` = executable folder. Manually selected paths take priority.

Keep `ffmpeg.exe` and `ffprobe.exe` together.

<img src="./images/settings-tool.png" width="518" alt="About shows the active yt-dlp version and relative path under Core tools">

For `no such option: --js-runtimes`, compare yt-dlp path and version in **About** with the copy used in your terminal.

[Automatic Updates](Automatic-Updates) · [Files and Cache](Files-and-Cache) · [Custom options](Use-Configuration#custom-options)

### Concurrent fragments

Parallel downloads within one stream. Ignored with aria2 or a manually selected yt-dlp config file.

## Links and playlists

### Force analysis

Skips built-in URL matching. Lets yt-dlp and gallery-dl try unrecognized links.

### Playlists

YouTube video links with `list=` can also point to a playlist.

<img src="./images/settings-playlists.png" width="518" alt="Options showing playlist prompts and an optional item limit">

- **Ask** — Choose each time.
- **Single video** — Ignore playlist.
- **Full playlist** — Include the whole list, subject to any limit.
- **High-risk prompt** — Ask before loading large or changing lists such as YouTube Mix.
- **Playlist count** — The maximum applies only when **Limit** is on.

### Clipboard

Use the clipboard button beside the URL to watch for new YouTube links. Existing clipboard text is ignored.

<img src="./images/settings-clipboard.png" width="518" alt="Clipboard monitoring button between the URL and Analyze">

**Options → Behavior**

<img src="./images/settings-behavior.png" width="405" alt="Options showing Download directly, Run immediately and automatic tool updates">

| Standard Mode | When you copy a link |
| --- | --- |
| Run immediately off | Fill the URL field |
| Run immediately on, Download directly off | Add to queue |
| Both on | Start downloading |

## Cookies

**Advanced → Network & Access**

<img src="./images/settings-network.png" width="518" alt="Network and Access with proxy, impersonation and cookie sources">

- **Auto select** — Match site against `./data/cookies/`. No match → continue without a cookie file.
- **Custom cookies.txt** — Netscape format required. Missing or invalid file can stop the request.

If browser access fails, use **File → Auto select → Manage Cookie → Add Cookie** for separate sign-in. Expired session → **Reacquire**.

With site access, **Save cookies to yt-dlp-gui** saves cookies for the current domain and its subdomains.

Regular browser requests with cookies refresh the file automatically. Incognito requests do not. Keep cookie files private.

## Browser impersonation

If required, enter a browser name such as `chrome` under **Advanced → Network & Access → --impersonate**.

## Reset settings

1. Finish downloads. Close the app and browser.
2. Rename `yt-dlp-gui.yaml` to an unused backup name.
3. Reopen the app.

Reset affects both executables in the same folder. To restore, close both programs, move the new file aside and restore the original name.
