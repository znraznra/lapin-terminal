# Technical reference

[Back to the README](../README.md) · [Architecture](ARCHITECTURE.md) · [Roadmap](ROADMAP.md) · [Work log](WORKLOG.md)

This is the overview of how Lapin Terminal is built. The detail is split into one file per area under [`technical/`](technical/), so parallel changes don't collide:

| Area | What it covers |
|---|---|
| [Terminal](technical/terminal.md) | Names, session gate, default terminal, rebuilding the patched tree, the weekly upstream check |

New areas get their own file here and a line in this table.

## Privacy rule

Terminal makes no network connections of its own. It stores its settings only in its own folder, `~/.config/cosmic/dev.lapinux.Terminal`. It never reads or writes COSMIC Terminal's settings (`com.system76.CosmicTerm`) or Alacritty's config.

## Build notes

- `makepkg` needs `cargo`, `git`, `just`, `clang` and `pkgconf`.
- It runs on x86_64 and aarch64.
- The package installs `/usr/bin/lapin-ux-terminal`, a desktop entry, a metainfo file, the app icon, COSMIC Terminal's GPL-3.0 licence and `CREDITS.md`. `TERM` is `xterm-256color`, as in COSMIC Terminal.
