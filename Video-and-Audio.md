[Home](Home) / Video and Audio

[Video](#video) · [Audio](#audio) · [Subtitles](#subtitles) · [Clips](#clips-and-chapters) · [Live streams](#live-streams)

Small download button beside each format selector → save video, audio or subtitles separately.

## Video

Available tracks depend on the site. Compatible containers depend on the selected tracks.

- **MKV** — Supports embedded cover art.
- **WebM** — Save thumbnail separately.
- Missing formats — Set **Options → Format list → Unknown-size formats** to **Off**. Some sites omit file sizes.

### Convert after download

Changing containers keeps the original codec.

**Advanced → Post-processing → Convert after download → Settings**

Example — H.265 video with AAC audio in MP4.

| Video | Audio | Container |
| --- | --- | --- |
| HEVC | AAC | MP4 |

## Audio

**Audio Mode → Download** includes cover art and tags when available.

### Audio output

**Best** — Best available audio in its original format.

`.opus` · `.m4a` · `.mp3` · `.flac` · `.wav`

`*` beside a format → some tracks may need re-encoding.

M4A is a container. AAC is a common audio codec inside it.

Language codes depend on source metadata. [Set a default audio language](Use-Configuration#choose-a-default-audio-track).

## Subtitles

**Original subtitles** come from the publisher. **Automatic subtitles** come from speech recognition.

Choose **No translation** to keep the source language. YouTube may rate-limit auto-translations more often.

### Subtitle options during conversion

- **Original** — Keep existing subtitle tracks.
- **Embed** — Add subtitles as a selectable track.
- **Burn in** — Make subtitles part of the picture. Always visible.

## Clips and chapters

Time range requires a known video duration. Start and end markers alone do not save a clip.

**Set start → Set end → Add range → Confirm**

Use **Precise cuts** for inaccurate start or end times. Requires re-encoding.

### Chapter markers

**Post-processing → Chapters**

- **Download** — Separate `.chapters.xml` file.
- **Embed** — Chapter markers inside the media file.

### Separate audio tracks

**Audio Mode → Save as → Split by chapter**

No chapters → one full audio file.

## Live streams

**Download live streams from the start** depends on how much history the site provides.

YouTube chat replay, when available → **Subtitles → `live_chat`**. Use the small download button to save as `.json`.
