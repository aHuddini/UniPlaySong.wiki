## 1. Install UniPlaySong

Either:

- In Playnite, open **Add-ons → Browse → Generic**, find **UniPlaySong** and install it, or
- download the latest `.pext` from [Releases](https://github.com/aHuddini/UniPlaySong/releases) and double-click it.

Restart Playnite when asked.

## 2. Get the download tools

UniPlaySong finds and downloads game music from YouTube using three free tools. You only need them for downloading;
music you already have plays without them.

| Tool | Get it from |
|---|---|
| yt-dlp | [yt-dlp releases](https://github.com/yt-dlp/yt-dlp/releases) (`yt-dlp.exe`) |
| Deno | [deno.com](https://deno.com/) (`deno.exe`) |
| FFmpeg | [ffmpeg.org](https://ffmpeg.org/download.html) (`ffmpeg.exe`) |

1. Put `yt-dlp.exe` and `deno.exe` in the **same folder**. yt-dlp finds Deno there on its own.
2. Put FFmpeg anywhere you like.
3. In Playnite: **Settings → Add-ons → Extension Settings → UniPlaySong → Setup → Tools**, and set the paths to
   `yt-dlp.exe` and `ffmpeg.exe`.

<img src="https://raw.githubusercontent.com/wiki/aHuddini/UniPlaySong/images/setup-tools.png" alt="Setup → Tools" width="560">

FFmpeg also powers the audio tools (normalize, trim, convert), so it's worth setting even if you never download.

## 3. Pick a Quick Start profile

Open **Quick Start → Profiles**. Each tile sets up the playback settings for one way of using Playnite, so you don't
have to visit every page. Click one; it takes effect the next time you select a game.

**Fullscreen** (couch and controller):

| Profile | What you get |
|---|---|
| Hover Preview, Short Clip (PS3 style) | Music follows the highlighted game and loops a 30-second clip of its track |
| Hover Preview, Full Track | Music follows the highlighted game and plays whole songs |
| Select to Play | Default music while you browse; a game's own music once you open it |
| Huddini Showcase | Everything on: crossfades, Live Effects, a volume boost, installed games only. Also sets your volume |
| Radio Mode (Random Game Music) | One continuous mix from your library (or Spotify) instead of per-game music |

**Desktop** (mouse and keyboard):

| Profile | What you get |
|---|---|
| Hover Preview, Short Clip (PS3 style) | Music follows your selection and loops a 30-second clip |
| Hover Preview, Full Track | Music follows your selection and plays whole songs |
| Background Mode (Default Music) | One ambient track the whole time; game music is off, so nothing interrupts it |
| Huddini Showcase | Same as the Fullscreen one |
| Radio Mode (Random Game Music) | Same as the Fullscreen one |

Not sure? Start with **Hover Preview, Full Track**.

Below the tiles, **Options** has four switches you can flip at any time: only play music for installed games, keep the
radio playing during games, use Spotify as the radio source, and turn on the reverb.

A profile only changes the settings it's about; everything else stays as you had it. **Undo** steps back the last
profile, and **Reset to my settings** goes back to how things were before you used Quick Start.

## Next

[Adding Music](Adding-Music): get songs for your games.
