UniPlaySong pauses on its own when something else needs your attention, and picks the song back up where it left off.
Each reason has its own switch, in the **Pauses** group of the settings.

## At a glance

| When... | Out of the box | Switch |
|---|---|---|
| You launch a game | Pauses, resumes when the game closes | **Pause on game launch** |
| You minimise Playnite | Pauses, resumes when restored | **Pause when minimized** |
| You close Playnite to the tray | Pauses, resumes when opened | **Pause when in the system tray** |
| The PC sleeps | Pauses, resumes on wake | Always on |
| You lock the PC (Win+L) | Keeps playing | **Pause when Windows is locked** |
| You switch to another window | Keeps playing | **Pause when Playnite loses focus** |
| You step away | Keeps playing | **Pause when idle** |
| Another app plays sound | Keeps playing | **Pause when another app plays audio** |
| A theme plays a video or opens an overlay | Pauses, resumes after | **Advanced → Theme Support** ([more](Supported-Themes#leave-these-on)) |

Pauses fade the music out and back in, so nothing cuts off abruptly.

## Common Events

**Pauses → Common Events**

<img src="https://raw.githubusercontent.com/wiki/aHuddini/UniPlaySong/images/pauses.png" alt="Pauses → Common Events" width="560">

### Playing a game

**Pause on game launch** fades the music out the moment you click Play, and brings it back when the game closes. Keep
it on: without it, UniPlaySong keeps playing in the background while you play.

**Except Radio Mode (Radio Plays Through Games, PS4-Style)** keeps [Radio Mode](Default-Music-and-Radio-Mode#radio-mode)
playing while a game runs, like music on a PS4. A game's own music still pauses.

### Locking and stepping away

- **Pause when Windows is locked:** pauses on Win+L, resumes once you sign back in.
- **Pause when idle:** pauses after a stretch with no keyboard or mouse input (15 minutes to start with), and resumes on
  the next keypress. Only keyboard and mouse count as activity; controller input doesn't.

Rather not stop the music when you step away? Two softer options:

- **Live Effects → Volume → Fade down to 25% instead of pausing:** drops quietly into the background, back up on the next keypress.
- **Live Effects → Calm Down → Turn Calm Down on by itself...:** softens it instead. See [Calm Down](Calm-Down).

### Window focus

- **Pause when minimized** and **Pause when in the system tray:** on out of the box.
- **Pause when Playnite loses focus:** pauses when you switch to another app, resumes when you come back.
  - **Stay paused after focus returns:** waits for you to press Play.
  - **Ignore brief focus loss (alt-tab):** only pauses if you actually switch away, not if you open alt-tab and change
    your mind.

## External Audio

**Pauses → External Audio** pauses UniPlaySong when another app makes sound: a YouTube video, Discord, Spotify, anything.
Off out of the box.

<img src="https://raw.githubusercontent.com/wiki/aHuddini/UniPlaySong/images/external-audio.png" alt="Pauses → External Audio" width="560">

1. Tick **Pause when another app plays audio**.
2. Optional:
   - **Stay paused after the other audio stops (Desktop only):** press Play yourself to bring the music back.
     Fullscreen always resumes.
   - **Cut instantly, no fade effect:** for voice calls, or any time you want no overlap at all.
3. **Timing:**
   - **Pause after:** how long the other sound must play before the music pauses. At zero, even Windows notification
     sounds pause it; a second or two avoids that.
   - **Resume after:** how long the other sound must stay quiet before the music returns (2 seconds to start with). A
     short pause in a video won't bring the music back early.

### Ignored Apps

Some apps keep their sound open all the time and would keep UniPlaySong paused: screen recorders, streaming tools
(OBS, ShadowPlay, XSplit), live wallpapers, RGB software. Add them to **Ignored Apps** by process name, without `.exe`
(for example `obs64`). Find the name in Task Manager's **Details** tab.

OBS, Wallpaper Engine, Sunshine, SignalRGB, Rainmeter and a few others are on the list already.

Music still won't come back? See [Troubleshooting](Troubleshooting#music-starts-paused-or-the-seek-bar-doesnt-move).

## Fullscreen

Everything above works in Fullscreen too. Two differences:

- **Pause when idle** only counts keyboard and mouse input, not the controller.
- After another app's sound stops, the music always comes back, whatever **Stay paused** is set to.
