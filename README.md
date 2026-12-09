# Lapin Terminal

An optional terminal for [Lapin UX](https://github.com/znraznra/lapin-ux), for people who just want a terminal that opens and works. It is based on [COSMIC Terminal](https://github.com/pop-os/cosmic-term) (epoch-1.11.0), shown as **Terminal**, with its own names and its own settings folder. Lapin UX does not install it: you choose to add it.

[Documentation](docs/TECHNICAL.md) · [Architecture](docs/ARCHITECTURE.md) · [Roadmap](docs/ROADMAP.md) · [Work log](docs/WORKLOG.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## Features

- Fast, GPU-drawn terminal, built on COSMIC Terminal and Alacritty's terminal library.
- Tabs, a menu, Settings and an About window, drawn to the Lapin UX look and following the light or dark theme.
- Asks before pasting text with a line break, which a shell would run straight away, and shows what is about to run.
- Own app ID (`dev.lapinux.Terminal`), window title and config, so it sits next to any other terminal, including COSMIC Terminal or your own Alacritty, without touching it.
- Lapin look and behaviour only inside a Lapin UX session. In any other session it behaves like stock COSMIC Terminal under its own names.
- Changes no default app and no shared desktop setting.
- No network connections of its own.

## Quick start

On Arch Linux or an Arch-based system:

```sh
git clone https://github.com/znraznra/lapin-terminal
cd lapin-terminal/packaging/arch
makepkg -sfi
```

`-f` rebuilds after a `git pull`, since the version number stays the same. Start it from the menu, or run `lapin-ux-terminal`.

To remove it:

```sh
sudo pacman -R lapin-ux-terminal
```

Your settings stay in `~/.config/cosmic/dev.lapinux.Terminal`.

## Documentation

| Page | What it covers |
|---|---|
| [Technical reference](docs/TECHNICAL.md) | Overview, privacy rule, build notes |
| [Terminal](docs/technical/terminal.md) | Names, session gate, default terminal, rebuilding the patched tree |
| [Architecture](docs/ARCHITECTURE.md) | How the pin and the patches fit together |
| [Roadmap](docs/ROADMAP.md) | What comes next and what is not planned |
| [Testing](TESTING.md) | How to check a change, and what needs a real display |

## Get involved

Test it and report what broke, or send a change: see [CONTRIBUTING.md](CONTRIBUTING.md). Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence

Lapin Terminal is GPL-3.0-only, see [LICENSE](LICENSE). That covers the project's own files (but not the licence text itself, which is the FSF's), the patches in `packaging/lapin-ux-terminal/` and the built program, and matches COSMIC Terminal, which is GPL-3.0-only too. Alacritty's terminal library, which COSMIC Terminal uses, is Apache-2.0 or MIT. Third-party credits are in [CREDITS.md](CREDITS.md).

Lapin Terminal is an independent project and is not affiliated with or endorsed by Microsoft, System76 or the Alacritty project. It ships no Microsoft logos, artwork or proprietary fonts.
