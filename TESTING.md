# Testing Lapin Terminal

How to check a change, and what still needs a real display. Read [CONTRIBUTING.md](CONTRIBUTING.md) first for the workflow.

## 0. Before you start

You need Arch Linux (or an Arch-based system), Rust, `git`, `cmake` and `python`. Terminal is built and installed with `makepkg` from `packaging/arch`. It builds Alacritty at the pinned commit and applies the patches in `packaging/lapin-ux-terminal/`.

## Stage A: the patches and the tests

Rebuild the patched tree, then test it. This needs no display and installs nothing:

```sh
git clone https://github.com/alacritty/alacritty.git ~/src/alacritty
git -C ~/src/alacritty checkout -B lapin-ux 94e7c8874e526b1e67b349d9ba30ddf81669119e
git -C ~/src/alacritty am "$PWD"/packaging/lapin-ux-terminal/*.patch
cd ~/src/alacritty && cargo test -p alacritty
```

Passing the tests shows the logic is right. It doesn't show that anything looks right, so the checks below are still needed.

## Stage B: run it on a real session

Build and install the package, then start Terminal from the menu or from another terminal:

```sh
cd packaging/arch
makepkg -sfi
lapin-ux-terminal
```

The `-f` matters after a `git pull`: the version number stays the same, and `makepkg` would otherwise reinstall the old build. Keep your settings folder in mind: `~/.config/dev.lapinux.Terminal` is the only place Terminal writes.

## What still needs a real display

- **Opening**: from the menu, with and without another Alacritty setup installed. The window is called Terminal and your own `~/.config/alacritty` is untouched.
- **Inside a Lapin session**: the Lapin look appears. Outside it, in COSMIC's own session, Terminal behaves like stock Alacritty.
- **Everyday use**: typing, copy and paste, scrollback, resizing, a full-screen program such as `htop`, and closing with a program still running.
- **Multi-line paste** (inside a Lapin session): copy three lines, paste them. The message bar should ask to confirm; Enter pastes, any other key cancels. A single line should paste at once.

When you report what you saw, say which items you checked and what you did not check.

## Checks before a pull request

- The patches apply at the pinned commit with `git am`.
- `git diff packaging/` shows only the intended change.
- `cd packaging/arch && makepkg -f` builds from a clean folder.
- `shellcheck -S warning -s bash -e SC2034,SC2154,SC2164 packaging/arch/PKGBUILD`
- `desktop-file-validate packaging/arch/dev.lapinux.Terminal.desktop`
- If you changed a document, the links in the README and `docs/` still point to real files.
