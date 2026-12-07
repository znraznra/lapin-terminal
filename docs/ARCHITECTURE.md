# How it fits together

[Back to the README](../README.md) · [Technical reference](TECHNICAL.md)

Lapin Terminal is not a new program. It is [Alacritty](https://github.com/alacritty/alacritty) at one pinned release, plus a small set of patches, built into a package of its own.

- **The pin.** `packaging/arch/PKGBUILD` downloads Alacritty at one full commit (v0.17.0). Nothing moves until the pin is changed on purpose.
- **The patches.** The files in `packaging/lapin-ux-terminal/` are applied in order. The first one only renames: program, app ID, window title, config folder, socket and log. Later patches add Lapin looks and behaviour, all behind the session gate.
- **The gate.** `lapin::enabled()` is true inside a Lapin UX session, or when `LAPIN_UX_TERMINAL=1`. Outside it, Terminal behaves like stock Alacritty under its own names.
- **Nothing shared is touched.** Terminal reads and writes only `~/.config/dev.lapinux.Terminal`. It has no link to the Lapin UX crates, so it builds and runs without Lapin UX.

Details are in the [technical reference](TECHNICAL.md).
