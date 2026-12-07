# Technical reference

[Back to the README](../README.md) · [Architecture](ARCHITECTURE.md) · [Roadmap](ROADMAP.md) · [Work log](WORKLOG.md)

This is the overview of how Lapin Terminal is built. The detail is split into one file per area under [`technical/`](technical/), so parallel changes don't collide:

| Area | What it covers |
|---|---|
| [Terminal](technical/terminal.md) | Names, session gate, default terminal, rebuilding the patched tree, the weekly upstream check |

New areas get their own file here and a line in this table.

## Privacy rule

Terminal makes no network connections of its own. It stores its data only in its own folder, `~/.config/dev.lapinux.Terminal`, and the socket and log files named `dev.lapinux.Terminal-*`.

## Build notes

- `makepkg` needs `cargo`, `git`, `cmake`, `pkgconf` and `python`.
- It runs on x86_64 and aarch64.
- The package installs `/usr/bin/lapin-ux-terminal`, a desktop entry and the Alacritty licence files. It does not install Alacritty's terminfo, so `TERM` is `xterm-256color`.
