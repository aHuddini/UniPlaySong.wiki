## Default music

Default music plays whenever there's no game music to play:

- the selected game has no songs,
- the game doesn't pass a filter you set (for example "installed games only"),
- in Fullscreen with Select to Play, while you scroll the grid.

It's on out of the box, with a bundled ambient track. Turn it off in **Playback → Default Music** to keep those games
silent instead.

### Where the default music comes from

Pick one source in **Playback → Default Music**:

| Source | Plays |
|---|---|
| Bundled preset | Ambient tracks that come with UniPlaySong (the starting choice) |
| A music file of your own | One song you choose |
| The active theme's UPS audio file | The Fullscreen theme's own background track |
| A random game from your library | A song you already downloaded for some other game |
| Custom Folders | Songs shuffled from folders on your PC |
| Handpicked Games | Music from games you choose |
| Games marked with a Completion Status | Music from games you've beaten or completed (or any status you pick) |
| Audio from game trailer | The sound of the game's trailer (needs the Extra Metadata Loader add-on and FFmpeg) |
| Spotify desktop app | Spotify, which must be open |

Moving between games without music keeps the same default song going. When it ends, the next one starts.

## Radio Mode

Radio Mode ignores which game you select and plays one continuous mix, like a radio in the background. While it's on,
it replaces both game music and default music.

<img src="https://raw.githubusercontent.com/wiki/aHuddini/UniPlaySong/images/radio-mode.png" alt="Playback → Music Mode" width="560">

**Turn it on:** **Playback → Music Mode → Enable Radio Mode**, the Radio Mode profile in [Quick Start](Getting-Started#3-pick-a-quick-start-profile),
or `[UPS] Radio Mode` in Fullscreen's Extensions menu.

**What it plays** (same page):

| Source | Plays |
|---|---|
| Full Library | Every song you have, from every game (the starting choice) |
| Spotify Desktop App | Spotify, paused and resumed for you when a game starts, a video plays or you lock the PC |
| Handpicked Games | Only the games you choose |
| Games marked with a Completion Status | Only games with the statuses you pick |
| Custom Folders | Songs from folders on your PC |

Things to know:

- Radio pauses when you launch a game, like game music. To keep it going through your games, PS4-style, turn on
  **Except Radio Mode (Radio Plays Through Games)** in **Pauses → Common Events**.
- Right-click a game → **UniPlaySong → Play Next in Radio Queue** to hear that game's music next.
- **General → Listening Behavior** can favour games you haven't played in a while, and picks a next song that flows
  from the current one.

## Which one do I want?

- **Each game's own music:** keep Radio Mode off; default music covers the gaps.
- **Background music that never changes as you browse:** Desktop's **Background Mode** profile, or Radio Mode.
- **A mix of all your game music:** Radio Mode with Full Library.
