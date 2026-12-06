How UniPlaySong decides what to play, where, and for how long. These settings are in the **Playback** group.

| Page | Decides |
|---|---|
| [Startup](#startup) | Which modes get music, and whether it starts on its own |
| [Music Mode](#music-mode) | Short previews or whole songs, and [Radio Mode](Default-Music-and-Radio-Mode#radio-mode) |
| [Default Music](Default-Music-and-Radio-Mode) | What plays for games without songs |
| [Randomization](#randomization) | Which of a game's songs plays, and what happens when it ends |
| [Trigger Methods](Music-Filters) | Which games get their own music |
| [Global Override](#global-override) | Master switches, resuming, and the settle delay |

## Startup

**Playback → Startup**

<img src="https://raw.githubusercontent.com/wiki/aHuddini/UniPlaySong/images/startup.png" alt="Playback → Startup" width="560">

**Play game music in** and **Play default music in** choose the modes: Desktop only, Fullscreen only, both, or never.
Both start out on Desktop + Fullscreen. Examples:

- Music only on the couch: set both to **Fullscreen only**.
- Game music in Fullscreen, a calm ambient track at the desk: game music **Fullscreen only**, default music
  **Desktop + Fullscreen**. Where game music doesn't play, every game gets the default music.

[Radio Mode](Default-Music-and-Radio-Mode#radio-mode) plays wherever game music or default music does.

**Play automatically on first launch (Desktop Only)**: on out of the box. Turn it off and Desktop stays quiet after
Playnite starts until you press Play once; after that, music follows your selection for the rest of the session.

**Skip the first selection after switching to Fullscreen**: keeps quiet on the first game you land on, so a theme's intro
or login screen isn't talked over.

## Music Mode

**Playback → Music Mode**

**Enable Preview Mode** plays just the opening of each song (30 seconds to start with), then starts it again, so you
hear a quick taste of every game as you browse. The **Hover Preview, Short Clip** profile in
[Quick Start](Getting-Started#3-pick-a-quick-start-profile) turns this on.

Radio Mode is on the same page; see [Default Music and Radio Mode](Default-Music-and-Radio-Mode#radio-mode).

## Randomization

**Playback → Randomization**

<img src="https://raw.githubusercontent.com/wiki/aHuddini/UniPlaySong/images/randomization.png" alt="Playback → Randomization" width="560">

For games with more than one song:

| Setting | Out of the box | What it does |
|---|---|---|
| **Shuffle a new song each time you select a game (Switch Mode)** | On | Come back to a game later and a different song plays |
| **Pick a new song when the current one ends (Loop Mode)** | On | Stay on a game and its songs take turns, instead of one looping |
| **Stop when the song ends** | Off | Plays each song once, then silence until you pick another game |

A game with one song repeats it, unless **Stop when the song ends** is on. To hear one song first every time, set a
[primary song](Adding-Music#the-primary-song).

**Play music while browsing Playnite's Random Game Picker**: each game the picker suggests plays its music as you click
**Pick Another**. On out of the box.

## Global Override

**Playback → Global Override**

<img src="https://raw.githubusercontent.com/wiki/aHuddini/UniPlaySong/images/global-override.png" alt="Playback → Global Override" width="560">

- **Enable Music**: the master switch for game music. Off leaves only default music or Radio Mode. The Desktop
  **Background Mode** profile turns it off on purpose.
- **Suppress Playnite Vanilla Theme Music**: stops Playnite's own Fullscreen music playing at the same time as
  UniPlaySong. Keep it on.
- **Resume song from last played position**: go back to a game and its song carries on where it stopped. Retro chiptune
  songs always start from the beginning.
- **Resume default music from last played position**: when a game's music hands back to the default music, the default
  song carries on instead of restarting.
- **Wait for the selection to settle before playing game music (Fullscreen)**: default music keeps playing while you
  scroll, and a game's music starts once you stop on it (3 seconds to start with), like the PS5 home screen. If it seems
  to do nothing with your theme, see [Supported Themes](Supported-Themes#other-fullscreen-themes).

## Related

- How songs fade in, fade out and crossfade: [Fades and Crossfades](Fades-and-Crossfades)
- When the music pauses on its own: [Pauses](Pauses)
