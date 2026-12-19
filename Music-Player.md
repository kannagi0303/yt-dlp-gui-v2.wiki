[Home](Home) / Music Player

## Desktop app

**Audio Mode** → Add a link and play. No need to save an audio file first.

<img src="./images/music-player.png" width="518" alt="Playback controls with Mix and playback order on the right, above Download">

Use the arrow next to **M** to change playback order. **Repeat one** loops the current track.

Lyrics follow playback when timed lyrics are available. Replay can use [cached audio](Files-and-Cache#cache).

To keep a track, choose [Download → Audio output](Video-and-Audio#audio-output).

### Mix

Select **M** to choose how much of each track to play.

| Mode | Playback range |
| --- | --- |
| Full song | Entire track or selected range |
| Skip quiet edges | Track without quiet sections at the start and end |
| Highlight | A section picked by audio analysis |

## Browser extension

**Add to music playlist** saves the source URL. The player requests a stream when you play the track.

Playlists stay in the browser. **Import from GUI**, when available, copies the desktop playlist once.

- **Open** — `.m3u` or `.m3u8` with web links. Local paths and HLS playlists unsupported.
- **Save** — `music.m3u8` with source links and track info. No audio files included.

### Example playlist

Save [music.m3u8](https://raw.githubusercontent.com/wiki/kannagi0303/yt-dlp-gui-v2/examples/music.m3u8) as UTF-8. Replace the link or add more links, one per line.

```text
#EXTM3U
https://youtu.be/yWKyrK7YpcA
```
