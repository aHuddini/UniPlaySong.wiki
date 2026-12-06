How music arrives and leaves. Find it in **Live Effects → Fade Transitions**.

<img src="https://raw.githubusercontent.com/wiki/aHuddini/UniPlaySong/images/fades.png" alt="Fade Transitions" width="560">

## Fade length

- **Fade in:** how long a song takes to come in when you select a game. Longer is smoother.
- **Fade out:** how long it takes to leave. Shorter is snappier.

Starting values: 0.5 seconds in, 0.3 seconds out. For a calmer, console-style feel try about 1 second in and 0.8 out.

## Between songs

These apply when UniPlaySong moves to the next song on its own: in [Radio Mode](Default-Music-and-Radio-Mode#radio-mode), or
when a game's song ends and another starts.

| Setting | What you hear |
|---|---|
| **Fade out before a song ends** | The song fades over its last seconds instead of stopping dead |
| **True crossfade — overlap the two tracks** | DJ-style: the next song starts while the current one is still fading out |

**Crossfade length:** 9 seconds sounds the most natural; shorter feels abrupt. Songs that are too short for the
crossfade use a normal fade instead. Picking a song yourself still switches straight away.

Radio Mode with a true crossfade is the closest thing to a continuous DJ mix of your library.

## Fade shape

**Advanced** sets the shape of the fade rather than its length:

| Curve | Feels |
|---|---|
| Linear | Steady |
| Quadratic | A gentle curve |
| Cubic | Drops away quickly, then lingers (the fade-out default) |
| S-Curve | Gentle start and end, quicker middle |
| Logarithmic | Quick change first, long tail |

The curves apply while [Live Effects](Live-Effects) or the [visualizer](Visualizers) is on.
