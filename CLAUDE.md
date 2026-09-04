# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Sublime Text 4 package (build 4050+) shipping two coupled files — no build,
compile, lint, or test step. "Testing" is visual: apply the theme in Sublime and
look.

- **Gold Rose.sublime-color-scheme** — syntax colors. Defines the palette as
  `variables`, wires editor `globals` (including `background`/`foreground`/`accent`,
  which Adaptive reads), and ~40 scoped `rules`.
- **Gold Rose.sublime-theme** — window chrome (sidebar, tabs, status bar, panels).
  `extends` the built-in `Adaptive.sublime-theme`, so it has no package
  dependencies.

## Architecture / the coupling that matters

Adaptive derives chrome from the *active color scheme's* `background`,
`foreground`, and `accent` globals (exposed to the theme as `--background` /
`--foreground` / `--accent`). So the theme and color scheme are not independent:

- The theme's `variables` block hardcodes hexes (e.g. `gold_rose_bg #1a1416`,
  `gold_rose_accent #B76E79`) that mirror the color scheme's palette. **Change a
  core palette color and you must update it in both files** — they do not share a
  source. The README palette table is a third copy to keep in sync.
- Theme rules exist mainly to pin the parts Adaptive would otherwise auto-compute
  by blending `--background` toward black/white (`dark_bg`/`medium_bg`/etc.,
  `status_bar`, `panel_control`, tabset). If chrome looks "washed" after a scheme
  change, that's an unpinned Adaptive blend, not a bug in the pinned rule.

### Sublime theme layering (the sidebar divider technique)

`sidebar_container` uses two 9-slice layers, and this pattern recurs:
`layer0.tint` fills the whole element (`draw_center` true); `layer1` with
`draw_center:false` + `inner_margin:[0,0,1,0]` paints *only* a 1px strip on the
right edge as the rose divider; `content_margin:[0,0,1,0]` reserves that strip so
`sidebar_tree` (which paints the file-tree background separately) doesn't cover
it. Regression to watch: if the column background is moved off `layer0` onto
`sidebar_tree` alone, the strip above the tree goes unpainted and the black
window ground shows through — keep the full fill on `sidebar_container` layer0.

## Release process (Package Control)

Versions are git tags; Package Control installs the highest tag. On release:

1. Add `messages/<version>.txt` with the changelog, and register it in
   `messages.json` (`"<version>": "messages/<version>.txt"`) — Package Control
   shows this file to users on update.
2. Tag the commit that includes those notes: `git tag -a <version> -m "…"`.
   The tag must point at the notes commit so the right changelog surfaces.

## Conventions

- **When merging to main, always add a release tag.**
- Merges to main are fast-forward (linear history). `main` is checked out in the
  primary worktree; merge into it from a worktree with
  `git -C <primary-worktree> merge --ff-only <branch>`.
- Conventional commits, no AI attribution.
