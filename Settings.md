[Home](Home) / Settings

[Tools](#tools) · [Use Configuration](Use-Configuration) · [Links](#links-and-playlists) · [Cookies](#cookies) · [Reset](#reset-settings)

## Shared settings

Same folder → `yt-dlp-gui.exe` and `yt-dlp-host.exe` sync settings via `yt-dlp-gui.yaml`.

## Tools

Auto-detection order

`./tools/<tool>/` → `./` → subfolders (up to 4 levels) → system `PATH`

`./` = executable folder. Manually selected paths take priority.

Keep `ffmpeg.exe` and `ffprobe.exe` together.

For `no such option: --js-runtimes`, compare yt-dlp path and version in **About** with the copy used in your terminal.

[Automatic Updates](Automatic-Updates) · [Files and Cache](Files-and-Cache) · [Custom options](Use-Configuration#custom-options)

### Concurrent fragments

Parallel downloads within one stream. Ignored with aria2 or a manually selected yt-dlp config file.

## Links and playlists

### Force analysis

Skips built-in URL matching. Lets yt-dlp and gallery-dl try unrecognized links.

### Playlists

YouTube video links with `list=` can also point to a playlist.

- **Single video** — Ignore playlist.
- **High-risk prompt** — Ask before loading large or changing lists such as YouTube Mix.

### Clipboard

Monitor icon → watch for new YouTube links. Existing clipboard text ignored.

In **Standard Mode**, **Run immediately** + **Download directly** can start downloads on copy.

## Cookies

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
