## No sound in Fullscreen

Check Playnite's own **Background Volume** first: **Menu → Settings → Audio → Background Volume**. At 0, UniPlaySong is
silent even though songs appear to play. UniPlaySong shows a warning when it spots this.

## No sound at all

- **Live Effects → Volume:** is the music volume above 0?
- **Playback → Startup:** are "Play game music in" and "Play default music in" set to the mode you're using?
- **Playback → Global Override:** is **Enable Music** on? (The Desktop **Background Mode** profile turns it off on purpose.)
- **Desktop:** if "Play automatically on first launch" is off, press Play once in the top panel after starting Playnite.
- Does the game have music? Right-click it → **UniPlaySong** shows the song count.

## Music starts paused, or the seek bar doesn't move

Usually **Pause when another app plays audio** (**Pauses → External Audio**) with an app that keeps its audio open:
screen recorders, streaming tools, live wallpapers. Either:

- add that app to **Ignored Apps** on the same page, or
- turn the pause off.

Not sure which app? Turn on **Advanced → Debug → Enable Debug Logging**, reproduce it, then look in `UniPlaySong.log`
for `External audio detected (source: ...)`.

Also check **Pauses → Common Events** for "Pause when Playnite loses focus" with "Stay paused after focus returns".

## Downloads fail

- **Setup → Tools:** are the paths to `yt-dlp.exe` and `ffmpeg.exe` right?
- Is `deno.exe` in the same folder as `yt-dlp.exe`?
- **Asked to prove you're not a bot:** update yt-dlp (`yt-dlp -U`) and make sure Deno is there. Setting a browser in
  **Setup → Downloads → Cookie Source** (Firefox works best) also helps.
- Use **Retry Failed Downloads** in the UniPlaySong menu to try again.

## Music plays over the theme's login screen music

Some Fullscreen themes play their own music on a login or welcome screen, and UniPlaySong starts on top of it. Turn on
**Advanced → Theme Support → Theme Compatible Login Skip (Fullscreen)**. UniPlaySong then waits for a key or controller
press before starting.

Only needed for themes that don't support UniPlaySong; see [Supported Themes](Supported-Themes).

## Music breaks at the PS5-Experience Welcome Hub

Turn on **Advanced → Theme Support → Enable PS5-Experience Theme Patch**. More in [Supported Themes](Supported-Themes#ps5-experience).

## Music clashes with trailers

If music and theme trailers play over each other, or the Extra Metadata Loader add-on misbehaves, look at
**Advanced → Theme Support → Pause music when a trailer or theme video plays**.

## Music stutters when scrolling fast

Turn on **General → Performance → Enable Song List Cache**.

## Still stuck?

1. Turn on **Advanced → Debug → Enable Debug Logging** and reproduce the problem.
2. Click **Open Log Folder** and grab `UniPlaySong.log`.
3. [Open an issue](https://github.com/aHuddini/UniPlaySong/issues) with the log and what you did.
