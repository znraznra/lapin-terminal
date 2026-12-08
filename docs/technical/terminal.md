# Terminal (`lapin-ux-terminal`)

Lapin Terminal is based on [COSMIC Terminal](https://github.com/pop-os/cosmic-term) (tag
epoch-1.11.0, pinned commit `699ac42`), shown to people as **Terminal**. It is carried as a patch
set in `packaging/lapin-ux-terminal/` and built by `packaging/arch/PKGBUILD`
(`cd packaging/arch && makepkg -sfi`; the `-f` matters after a `git pull`, because the version
number stays the same and `makepkg` would otherwise reinstall the old build). Until
7 December 2026 it was a patch set on Alacritty v0.17.0.

## Names
Own names everywhere, so nothing collides with a user's own `cosmic-terminal` or `alacritty`
package:

| | Lapin Terminal | COSMIC Terminal |
|---|---|---|
| Binary | `lapin-ux-terminal` | `cosmic-term` |
| App ID / window class | `dev.lapinux.Terminal` | `com.system76.CosmicTerm` |
| Window title | Terminal | COSMIC Terminal |
| Settings | `~/.config/cosmic/dev.lapinux.Terminal/v1/` | `~/.config/cosmic/com.system76.CosmicTerm/v1/` |
| Icon | `dev.lapinux.Terminal` (the `>_` icon) | `com.system76.CosmicTerm` |
| `TERM` | `xterm-256color` | `xterm-256color` |

COSMIC Terminal's settings and Alacritty's config locations (`~/.config/alacritty`,
`~/.alacritty.toml`, `/etc/alacritty`) are never read, so a user's own setup is never picked up
or changed. Terminal reads the desktop's light or dark theme, and never writes it.

## Session gating
`src/lapin.rs` holds the gate: `lapin::enabled()` is true when `XDG_CURRENT_DESKTOP` contains
`LapinUX`, or `LAPIN_UX_TERMINAL=1` forces it. Inside it, Terminal draws the Lapin look:

- A title bar with the app icon and "Terminal" on the left, and minimise, maximise and close.
- Tabs with a close button and a + button for a new tab.
- A menu with New tab, New window, Settings and About.
- A Settings window (appearance, font, profile, behaviour) and an About Lapin Terminal window.
- Colours from Lapin UX's scheme, light or dark as the desktop is set.

Outside it, Terminal behaves like stock COSMIC Terminal under its own names.

## Safer paste
Inside a Lapin session, pasting text that contains a line break (`\n` or `\r`) opens a sheet
first, because a shell runs such text as soon as it arrives. The sheet says how many lines are
about to be pasted and shows the first eight, each cut at 120 characters. Paste (or Enter) pastes
into the tab and pane the paste came from, which are noted before the clipboard is read, so
switching tabs while the read is under way can't send it elsewhere; Cancel, Esc or a click outside drops it. It covers every way of
pasting: the shortcut, the primary selection, middle-click and drag and drop. Text on one line is
pasted straight away.

## Default terminal
Installing Terminal changes no default app. To make it the default, pick it in Settings > Apps >
Default apps > Terminal, which lists it because its desktop entry is a `TerminalEmulator`. That
is an ordinary choice of the user, so other desktops that read the same default see it too.

- Lapin UX's Explorer "Open in Terminal" uses that choice. With none set, it opens COSMIC
  Terminal when that is installed.
- Lapin UX's own Terminal entries (the Super+X menu and the desktop's "Open in Terminal") do not
  read the default. They open COSMIC Terminal when that is installed.

## Coexistence with Lapin UX
- Lapin UX does not install Terminal and does not list it as a Lapin package. Terminal changes
  no shared setting, so Lapin UX's uninstall has nothing of it to restore.
- Uninstall: `sudo pacman -R lapin-ux-terminal`. Your Terminal settings in
  `~/.config/cosmic/dev.lapinux.Terminal` are kept. If you had picked Terminal as your default, pick
  another one in Settings afterwards.

## Rebuilding and upstream
From a clone of this repository:
```sh
git clone https://github.com/pop-os/cosmic-term.git ~/src/cosmic-term
git -C ~/src/cosmic-term checkout -B lapin-ux 699ac42384b917029082d45a01a9261a4ba75c45
git -C ~/src/cosmic-term am "$PWD"/packaging/lapin-ux-terminal/*.patch
```
After changing the tree, regenerate the patches from that branch:
```sh
rm packaging/lapin-ux-terminal/*.patch
git -C ~/src/cosmic-term format-patch --zero-commit --no-signature \
    -o "$PWD"/packaging/lapin-ux-terminal 699ac42..lapin-ux
```
`.github/workflows/terminal-upstream.yml` tries the patches weekly on COSMIC Terminal's newest
`epoch-X.Y.Z` tag and opens an issue when they no longer apply.
