[Home](Home) / Files and Cache

## Cache

Temporary storage during download and processing. Finished files move to the output folder.

[Music Player](Music-Player) can reuse cached audio for replay. Use **Download** to keep a copy outside the cache.

| Location | Path |
| --- | --- |
| Default | `./cache` |
| Windows | `%TEMP%\yt-dlp-gui-v2-<id>` |

`./` = executable folder. `<id>` = installation ID.

Restart after changing location. Stop playback and downloads before clearing cache.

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
