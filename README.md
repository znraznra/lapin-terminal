<p align="center">
  <img src="docs/assets/lapin-terminal-icon.svg" alt="Lapin Terminal icon: a white chevron prompt on a blue tile" width="120">
</p>

<h1 align="center">Lapin Terminal</h1>

<p align="center"><b>A terminal that opens and works, for the Lapin UX desktop.</b></p>

<p align="center">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/licence-GPL--3.0--only-blue"></a>
  <img alt="Status: preview" src="https://img.shields.io/badge/status-preview-orange">
  <img alt="Built with Rust" src="https://img.shields.io/badge/built%20with-Rust-b7410e">
  <img alt="Platform: Arch Linux" src="https://img.shields.io/badge/platform-Arch%20Linux-1793d1">
  <a href="https://coderabbit.ai"><img alt="Reviewed by CodeRabbit: number of reviews" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fznraznra%2Flapin-terminal%2Fbadges%2Fcoderabbit.json"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="docs/TECHNICAL.md">Technical reference</a> ·
  <a href="TESTING.md">Testing</a> ·
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

Lapin Terminal is the optional terminal for [Lapin UX](https://github.com/znraznra/lapin-ux). It is [COSMIC Terminal](https://github.com/pop-os/cosmic-term) with its own names, its own settings folder and the Lapin look. Lapin UX does not install it. You add it when you want it.

## Features

- A GPU-drawn terminal built on COSMIC Terminal and Alacritty's terminal library.
- Tabs, a menu, Settings and an About window in the Lapin UX style, following the light or dark theme.
- A confirmation before pasting text with a line break, so a shell does not run it straight away.
- Its own app ID (`dev.lapinux.Terminal`), window title and settings. It sits next to COSMIC Terminal or any Alacritty setup and leaves them alone.
- The Lapin look only appears in a Lapin UX session. Anywhere else, it behaves like stock COSMIC Terminal under its own names.
- It changes no default application and no shared desktop setting.
- It makes no network connections of its own.

## Quick start

You need Arch Linux or an Arch-based system.

```bash
git clone https://github.com/znraznra/lapin-terminal
cd lapin-terminal/packaging/arch
makepkg -sfi
```

Start it from the application menu, or run `lapin-ux-terminal`. The `-f` flag rebuilds after a `git pull`, because the version number does not change between builds.

To remove it:

```bash
sudo pacman -R lapin-ux-terminal
```

Your settings stay in `~/.config/cosmic/dev.lapinux.Terminal`. Remove that folder too if you want them gone.

## Documentation

| Page | What it covers |
|---|---|
| [Technical reference](docs/TECHNICAL.md) | Overview, privacy rule, build notes |
| [Terminal](docs/technical/terminal.md) | Names, the Lapin session check, rebuilding the patched tree |
| [Architecture](docs/ARCHITECTURE.md) | How the pinned source and the patches fit together |
| [Roadmap](docs/ROADMAP.md) | What comes next, and what is not planned |
| [Testing](TESTING.md) | What to check, and what needs a real display |

## Get involved

Testing on your own computer is as useful as a code change. See [CONTRIBUTING.md](CONTRIBUTING.md) to report a problem or send a patch, and please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Licence and credits

Lapin Terminal is GPL-3.0-only, see [LICENSE](LICENSE). That covers the project's own files (but not the licence text itself, which is the FSF's), the patches in `packaging/lapin-ux-terminal/` and the built program, and matches COSMIC Terminal, which is GPL-3.0-only too. Alacritty's terminal library, which COSMIC Terminal uses, is Apache-2.0 or MIT. Third-party credits are in [CREDITS.md](CREDITS.md).

Lapin Terminal is an independent project. It is not affiliated with or endorsed by Microsoft, System76 or the Alacritty project, and it ships no Microsoft logos, artwork or proprietary fonts.
