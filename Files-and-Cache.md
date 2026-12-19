[Home](Home) / Files and Cache

## Cache

Temporary storage during download and processing. Finished files move to the output folder.

**Options → Cache**

<img src="./images/files-cache.png" width="518" alt="Cache location, usage and cleanup controls">

| Location | Path |
| --- | --- |
| Default | `./cache` |
| Windows | `%TEMP%\yt-dlp-gui-v2-<id>` |

`./` = executable folder. `<id>` = installation ID.

Restart after changing location.

### Cleanup

Stop playback and downloads first. Close other running copies of the app or host.

- **Clear expired** — Remove expired audio only.
- **Clear audio** — Remove all cached audio.
- **Clear all** — Clear app cache, including audio.

[Music Player](Music-Player) can replay cached audio. Use **Download** to keep a copy outside the cache.

## Output folder

| Change made in | Affects |
| --- | --- |
| Desktop app | All queued items |
| Browser extension | Only items using the previous default |
| [MCP](MCP) with Desktop selected | Current task only |

**Browser download** uses the browser's download folder.

## File time

**Use video upload date** sets file modification time when available. Config options `--mtime` and `--no-mtime` take priority.

## Files with the same name

- **Auto rename** / **Replace** — Entire batch.
- **Cancel** — Skip conflicting files only.

[Add video ID to file names](Use-Configuration#add-the-video-id-to-the-file-name) to distinguish similar titles.
