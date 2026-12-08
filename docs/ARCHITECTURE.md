# How it fits together

[Back to the README](../README.md) · [Technical reference](TECHNICAL.md)

Lapin Terminal is not a new program. It is [COSMIC Terminal](https://github.com/pop-os/cosmic-term) at one pinned release, plus a small set of patches, built into a package of its own.

- **The pin.** `packaging/arch/PKGBUILD` downloads COSMIC Terminal at one full commit (`699ac42`, tag epoch-1.11.0). Nothing moves until the pin is changed on purpose.
- **The patches.** The files in `packaging/lapin-ux-terminal/` are applied in order:
  1. **Own names**: program, app ID, window title, settings, desktop entry, metainfo and icon.
  2. **Lapin look**: the title bar with the app icon and window buttons, tabs, the menu, the Settings and About windows, all drawn in `src/lapin.rs` with Lapin UX's colours.
  3. **Safer paste**: a sheet that asks before pasting text with a line break.
- **The gate.** `lapin::enabled()` is true inside a Lapin UX session, or when `LAPIN_UX_TERMINAL=1`. Patches 2 and 3 only act behind it, and the settings they add only count behind it: outside a Lapin session the scrollback stays at stock COSMIC Terminal's 100,000 lines, whatever was saved in a Lapin session. Outside it, Terminal behaves like stock COSMIC Terminal under its own names.
- **Nothing shared is touched.** Terminal reads and writes only its own settings, `~/.config/cosmic/dev.lapinux.Terminal`. It reads the desktop's light or dark theme but never changes it. It has no link to the Lapin UX crates, so it builds and runs without Lapin UX.

Details are in the [technical reference](TECHNICAL.md).
