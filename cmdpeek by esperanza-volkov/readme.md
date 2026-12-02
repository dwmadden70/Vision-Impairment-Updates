# TUI Changes Summary

![Alt text](assets/image.png)

> [!WARNING]
> This is a drop in replacement for an older version of 'exp' at 'https://esperanza-volkov.github.io/cmdpeek/

- Replaces dim or light grey to yellow or cyan for greater readbility on dark mode terminal backgrounds.
- Changes color from dim and light greys
- Wraps long option labels and terminal UI text across lines instead of clipping it with an ellipsis.
- Keeps wrapped rows readable with indented continuation lines and selection highlighting.
- Calculates list space and scrolling from the rendered line count, keeping the active row visible.
- Limits the active description to three sentences when they fit in three lines; otherwise prefers two sentences, with a hard four-line maximum.
- Adds `wrapText` for width-based wrapping, `fitDescription` for sentence-aware previews, and `boldGreen` for selected option styling.
- Verified JavaScript syntax and tested wrapping, sentence selection, and the four-line description limit in simulated terminal widths.
