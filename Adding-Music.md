## Download music for a game

Needs yt-dlp, Deno and FFmpeg set up (see [Getting Started](Getting-Started)).

1. Right-click a game → **UniPlaySong → Download Music**.
2. Pick the album or playlist that matches the game.
3. Tick the songs you want and download.

The songs are ready straight away; select the game to hear them.

**Several games at once:** select them, right-click → **UniPlaySong → Download All**.

**New games:** UniPlaySong downloads music for games you add to Playnite on its own, once they're installed. Turn this
off in **Setup → Automations**.

Downloads that failed can be tried again with **Retry Failed Downloads** in Playnite's main menu → **Extensions → UniPlaySong**.

**Fullscreen:** open a game's menu → **Extensions → UniPlaySong → Download Music**; it works with the controller.

## Use your own files

Right-click a game → **UniPlaySong**:

- **Add Music File** or **Add Music Folder** copies songs in.
- **Open Music Folder** opens the game's folder, so you can drop files in or delete them yourself.

In Fullscreen the same entries, plus **Delete Songs**, are under the game's menu → **Extensions → UniPlaySong → Manage Music**.

Each game's songs live in their own folder:

```
%APPDATA%\Playnite\ExtraMetadata\UniPlaySong\Games\<game id>\
```

(A portable Playnite keeps this folder inside its own install folder.)

**Supported formats:** MP3, OGG, FLAC, WAV, M4A, AAC, WMA, AIF and MIDI, plus retro chiptune formats such as NES
(`.nsf`), SNES (`.spc`), Sega Genesis (`.vgm`/`.vgz`), Game Boy (`.gbs`), PC Engine (`.hes`) and PlayStation (`.psf`).

## The primary song

When a game has several songs, one is picked at random each time you select it. To always hear a particular song first,
right-click the game → **UniPlaySong → Set Primary Song** (in Fullscreen: **Primary Song → Set Primary Song**). It plays first the first time you select
that game in a session; after that, the others take turns.

## Coming from PlayniteSound?

**Advanced → Migration → Import from PlayniteSound** copies your existing game music over. Your PlayniteSound files
stay where they are.

## Next

What you'll hear and when: [Desktop Mode](Desktop-Mode) or [Fullscreen Mode](Fullscreen-Mode).
