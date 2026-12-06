UniPlaySong works with any Playnite theme. Some themes go further and show what's playing, add music controls or a
visualizer; a few need a setting switched on to behave. Theme settings live in **Advanced → Theme Support**.

## Themes

| Theme | Mode | What to do |
|---|---|---|
| **ANIKI REMAKE** | Fullscreen | Nothing: supported out of the box, including pausing for its intro and trailer videos |
| **Solaris** | Fullscreen | Nothing: supported out of the box |
| **PS5-Experience** | Fullscreen | Turn on **Enable PS5-Experience Theme Patch** (below) |
| **UniPlaySong Demo (Fullscreen)** | Fullscreen | Nothing. A demo theme with Now Playing, the visualizer, Spotify and player pages; download the `.pthm` from [Releases](https://github.com/aHuddini/UniPlaySong/releases) |
| Any other theme | Either | Works as normal. If music plays over the theme's login or welcome screen, see [Other Fullscreen themes](#other-fullscreen-themes) |

## PS5-Experience

Turn on **Advanced → Theme Support → Enable PS5-Experience Theme Patch**. Without it, the music can briefly break or switch
songs at the Welcome Hub and other hub screens.

<img src="https://raw.githubusercontent.com/wiki/aHuddini/UniPlaySong/images/theme-support.png" alt="Theme Support" width="560">

## Other Fullscreen themes

Themes that don't support UniPlaySong may play their own music on the login or welcome screen, and UniPlaySong starts
over it. Turn on **Advanced → Theme Support → Theme Compatible Login Skip (Fullscreen)**: UniPlaySong then waits until you
press a key or a controller button before starting the music.

Leave it off for themes that support UniPlaySong; they handle this themselves.

**Settle delay not working?** Some themes switch between default and game music on their own. If you use **Wait for the
selection to settle** (**Playback → Global Override**) and it has no effect with your theme, turn on **Enable Game Hover
Delay Patch** in **Advanced → Theme Support**.

## Leave these on

The **Theme Developer Options** on the same page (pausing for theme overlays, theme videos and trailers) are on by
default. Turn them off only if a theme's author asks you to.

## For theme authors

Want your theme to show UniPlaySong's music, controls or visualizer? See the
[theme integration guide](https://github.com/aHuddini/UniPlaySong/blob/main/docs/dev_docs/Theme%20Support/THEME_INTEGRATION_GUIDE.md).
