# Credits

Lapin Terminal is a fork of [Alacritty](https://github.com/alacritty/alacritty),
carried as a patch set. Alacritty and its Rust crates keep their own licences.
The patches and the built program follow Alacritty's terms (Apache-2.0 or MIT).
The other files in this repository are MIT-licensed.

| Component | Use | Licence | How it gets here | Source |
|---|---|---|---|---|
| Alacritty | The terminal itself, at the pinned commit `94e7c88` (v0.17.0) | Apache-2.0 OR MIT | downloaded by `makepkg`, then patched | [alacritty/alacritty](https://github.com/alacritty/alacritty) |
| Rust crates used by Alacritty | Windowing, fonts, terminal emulation, OpenGL | Various, mostly MIT and Apache-2.0 | downloaded by `cargo` at the versions in Alacritty's `Cargo.lock` | [crates.io](https://crates.io) |
| FreeType and Fontconfig | Font loading and lookup | FreeType License and MIT | installed as dependencies | [freetype.org](https://freetype.org), [fontconfig.org](https://www.fontconfig.org) |
| Lapin UX | The desktop this terminal is made for; it does not install Terminal | GPL-3.0-only | not part of this package | [znraznra/lapin-ux](https://github.com/znraznra/lapin-ux) |

## Trademarks

Microsoft, Windows, Fluent and Selawik are trademarks of Microsoft. COSMIC is a
trademark of System76. Alacritty is the name of the upstream project. Lapin
Terminal is an independent open-source project and is not affiliated with,
sponsored or endorsed by Microsoft, System76, the Alacritty project or any other
trademark owner. It ships no Microsoft logos, artwork or proprietary fonts.
