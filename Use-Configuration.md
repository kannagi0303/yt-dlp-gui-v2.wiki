[Home](Home) / Use Configuration

[Custom options](#custom-options) · [Quality](#default-quality) · [File names](#file-names)

## Setup

1. Create `configs` beside `yt-dlp-gui.exe`.
2. Save this example as `./configs/1080p.txt` (UTF-8).

   ```text
   # Prefer MP4 + M4A, landscape or portrait
   -f "(bestvideo[height<=1080][width>=1080]/bestvideo[width<=1080])[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]/best"
   ```

3. Run `yt-dlp-gui.exe`. Select **Advanced → Source → Config → 1080p**.

File name without extension → menu name. Keep separate files for quick switching.

| File | Config |
| --- | --- |
| `./configs/1080p.txt` | **1080p** |
| `./configs/music.conf` | **music** |

The example falls back to a combined MP4, then any combined format. Fallback may exceed 1080p.

## Custom options

One option per line. Omit `yt-dlp.exe` and the URL.

`./configs/limited.txt` — Limit speed to 2 MiB/s. Retry up to 5 times. Use IPv4.

```text
--limit-rate 2M
--retries 5
--force-ipv4
```

Only some [yt-dlp options](https://github.com/yt-dlp/yt-dlp#configuration) are supported. Analysis can succeed even if an unsupported option blocks the download.

### Priority

- **Selected file** — Missing file stops download.
- **None** — Checks for `yt-dlp.conf` beside `yt-dlp.exe`. Falls back to app settings if absent.
- **Controlled by config** — Config takes priority. For example, `--limit-rate` overrides **Rate limit**.

Unsupported in config files — `--exec`, `--impersonate`, `--recode-video`.

## Default quality

Select a config before analysis. Analyze again after switching.

- `-S` — Sort available formats by preference.
- `-f` — Select matching formats. Overrides the app's format selection for regular desktop downloads.

### Prefer 720p

`./configs/720p.txt`

```text
-S "res:720,fps"
```

Prefer the highest resolution up to 720p, then higher frame rate. If all formats exceed 720p, prefer the lowest resolution.

### Choose a default audio track

`./configs/music.conf` — Lowest-quality Polish AAC track, if available.

```text
-f "worstaudio[language^=pl][acodec^=mp4a]"
```

Replace `pl` with your language code. Replace `worstaudio` with `bestaudio` for highest quality. No matching track → selection fails.

## File names

Regular desktop downloads only. Audio Mode, separate subtitle exports, browser extension and MCP use their own destinations.

| Option | Result |
| --- | --- |
| `-P` | Output folder |
| `-o` | File name or path |
| Absolute path in `-o` | Overrides `-P` |
| File name only in `-o`, no `-P` | Saves beside the executable |

Use a fixed folder path. Keep `.%(ext)s` at the end.

### Add the video ID to the file name

```text
-o "%(title)s [%(id)s].%(ext)s"
```

### Add upload date and video ID

```text
-o "D:/downloads/%(upload_date>%Y-%m-%d)s %(title)s [%(id)s].%(ext)s"
```

Example → `2026-12-05 Live Session [abc123].webm`
