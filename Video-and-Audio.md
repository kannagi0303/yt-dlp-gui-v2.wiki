[Home](Home) / Video and Audio

[Video](#video) · [Audio](#audio) · [Subtitles](#subtitles) · [Clips](#clips-and-chapters) · [Live streams](#live-streams)

Use the small download button beside a format to save just that track. This also works for subtitles.

<img src="./images/video-tracks.png" width="327" alt="Separate download buttons at the right of the Video and Audio rows">

## Video

Available tracks depend on the site. Compatible containers depend on the selected tracks.

- **MKV** — Supports embedded cover art.
- **WebM** — Save thumbnail separately.
- Missing formats — Set **Options → Format list → Unknown-size formats** to **Off**. Some sites omit file sizes.

<img src="./images/video-unknown-size.png" width="283" alt="Unknown-size formats set to Off">

### Convert after download

Changing the container alone keeps the original codecs.

Open **Advanced → Post-processing → Convert after download → Settings**.

<img src="./images/video-processing.png" width="393" alt="Post-processing options and the Enable switch beside conversion Settings">

Example — H.265 video with AAC audio in MP4. Turn on **Enable** before downloading.

<img src="./images/video-conversion.png" width="518" alt="HEVC video, AAC audio, MP4 container and original subtitles selected">

## Audio

**Audio Mode → Download** includes cover art and tags when available.

### Audio output

<img src="./images/audio-output.png" width="321" alt="Audio Mode download dialog with Best and the choice to split by chapter">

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

No **Range** row? Turn on **Advanced → Download control → Always show range selection**.

**Range → Time range** requires a known duration.

1. Move the playhead and select **Set start**.
2. Move it again and select **Set end**.
3. Select **Add range** for each clip, then **Confirm**.

<img src="./images/video-range.png" width="518" alt="A clip from 00:00:59.351 to 00:01:30.368 listed below the timeline">

Only listed ranges are saved. **Range → Chapters** combines adjacent chapters into one file.

Use **Precise cuts** for inaccurate start or end times. Requires re-encoding.

### Chapter markers

**Post-processing → Chapters**

- **Download** — Separate `.chapters.xml` file.
- **Embed** — Chapter markers inside the media file.

### Separate audio tracks

**Audio Mode → Download → Save as → Split by chapter**

No chapters → one full audio file.

## Live streams

**Download live streams from the start** depends on how much history the site provides.

YouTube chat replay, when available → **Subtitles → `live_chat`**. Use the small download button to save as `.json`.
