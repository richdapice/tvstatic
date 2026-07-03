# tvstatic

Soft, dependency-free terminal TV static — biased grayscale noise with a faint roll bar drifting down the screen, rendered with raw ANSI escapes. No frameworks, one file.

```
npx github:richdapice/tvstatic
```

Press **Ctrl-C** to exit. Resize your terminal any time — the field reflows.

## Install

```
npm install -g @richdapice/tvstatic
tvstatic
```

## Options

```
tvstatic [options]

  --intensity <f>    brightness of the noise, 0..1        (default: 0.45)
  --fps <n>          frames per second                    (default: 24)
  --roll <f>         roll-bar strength, 0 disables it     (default: 0.5)
  --ascii            use an ASCII ramp instead of grayscale blocks
  -h, --help         show this help
  -v, --version      show version
```

Examples:

```
tvstatic --intensity 0.7           # brighter, busier static
tvstatic --roll 0                  # flat noise, no rolling band
tvstatic --ascii                   # for terminals without 256-color
```

## How it works

Same four-part technique as its sibling [nightsky](https://github.com/richdapice/nightsky):

1. **Cells, not strings.** Each screen position is a `{ ch, fg }` object; a frame is a 2D grid of them.
2. **Scene as a function of time.** Every tick, `buildScene` fills the grid with grayscale noise. Squaring the random sample biases most cells dark, so it reads as *soft* low-contrast grain rather than harsh flicker. A roll bar — a bright band whose position is a pure function of `Date.now()` — drifts down and wraps, echoing an analog TV's vertical hold.
3. **Diff rendering.** `render(prev, next)` emits ANSI escapes only for cells that changed, switching the 256-color gray only when the level changes.
4. **A frame loop.** `setInterval` drives it; a full clear happens only on the first frame or a terminal resize.

Grayscale uses the xterm 256-color range (232–255); `--ascii` swaps to a ` .,:;+*oO8#@` density ramp for terminals without it.

## License

MIT
