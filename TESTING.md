# Testing Lapin Terminal

How to check a change, and what still needs a real display. Read [CONTRIBUTING.md](CONTRIBUTING.md) first for the workflow.

## 0. Before you start

You need Arch Linux (or an Arch-based system), Rust, `git`, `just`, `clang` and `pkgconf`. Terminal is built and installed with `makepkg` from `packaging/arch`. It builds COSMIC Terminal at the pinned commit and applies the patches in `packaging/lapin-ux-terminal/`.

## Stage A: the patches and the tests

Rebuild the patched tree, then test it. This needs no display and installs nothing:

```sh
git clone https://github.com/pop-os/cosmic-term.git ~/src/cosmic-term
git -C ~/src/cosmic-term checkout -B lapin-ux 699ac42384b917029082d45a01a9261a4ba75c45
git -C ~/src/cosmic-term am "$PWD"/packaging/lapin-ux-terminal/*.patch
cd ~/src/cosmic-term && cargo clippy --all-targets && cargo test
```

Passing the tests shows the logic is right. It doesn't show that anything looks right, so the checks below are still needed.

## Stage B: run it on a real session

Build and install the package, then start Terminal from the menu or from another terminal:

```sh
cd packaging/arch
makepkg -sfi
lapin-ux-terminal
```

The `-f` matters after a `git pull`: the version number stays the same, and `makepkg` would otherwise reinstall the old build. Keep your settings folder in mind: `~/.config/cosmic/dev.lapinux.Terminal` is the only place Terminal writes.

## What still needs a real display

- **Opening**: from the menu, next to COSMIC Terminal. The window is called Terminal, the menu and the dock show the `>_` icon, and COSMIC Terminal's own settings are untouched.
- **Title bar**: the icon and "Terminal" sit on the left; minimise, maximise and close work; dragging the bar moves the window and double-clicking it maximises.
- **Tabs**: + opens a tab, a tab's close button closes it, clicking a tab switches to it, and closing the last tab closes the window. A program exiting in a background tab closes that tab only.
- **Menu**: New tab, New window, Settings and About each open what they say. A click outside closes the menu.
- **Settings and About**: every control changes what it says and is kept after a restart. The About window shows the `>_` icon, the version and the credits.
- **Safer paste**: copy two or more lines and paste them. The sheet shows the line count and the first lines. Check Paste, Enter, Cancel, Esc and a click outside. Repeat with middle-click (primary selection) and by dragging text onto the window. One line pastes without a sheet.
- **Theme**: switch the desktop between light and dark; Terminal follows.
- **Outside a Lapin session**, in COSMIC's own session: Terminal looks and behaves like stock COSMIC Terminal, pastes without a sheet, and is still called Terminal.
- **Everyday use**: typing, copy and paste, scrollback, resizing, a full-screen program such as `htop`, and closing with a program still running.

When you report what you saw, say which items you checked and what you did not check.

## Checks before a pull request

- The patches apply at the pinned commit with `git am`.
- `git diff packaging/` shows only the intended change.
- `cd packaging/arch && makepkg -f` builds from a clean folder.
- `shellcheck -S warning -s bash -e SC2034,SC2154,SC2164 packaging/arch/PKGBUILD`
- `desktop-file-validate packaging/arch/dev.lapinux.Terminal.desktop`
- If you changed a document, the links in the README and `docs/` still point to real files.
