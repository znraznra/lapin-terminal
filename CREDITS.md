# Credits

Lapin Terminal is based on [COSMIC Terminal](https://github.com/pop-os/cosmic-term)
by System76, carried as a patch set. COSMIC Terminal is GPL-3.0-only, so the
patches in `packaging/lapin-ux-terminal/` and the built program are GPL-3.0-only.
COSMIC Terminal's Rust crates keep their own licences. The other files in this
repository are GPL-3.0-only as well.

| Component | Use | Licence | How it gets here | Source |
|---|---|---|---|---|
| COSMIC Terminal | The terminal itself, at the pinned commit `699ac42` (epoch-1.11.0) | GPL-3.0-only | downloaded by `makepkg`, then patched | [pop-os/cosmic-term](https://github.com/pop-os/cosmic-term) |
| libcosmic | Widgets, window, theme | MPL-2.0 | downloaded by `cargo` at the version in COSMIC Terminal's `Cargo.lock` | [pop-os/libcosmic](https://github.com/pop-os/libcosmic) |
| Alacritty's terminal library (`alacritty_terminal`) | Terminal emulation | Apache-2.0 | downloaded by `cargo` at the version in COSMIC Terminal's `Cargo.lock` | [alacritty/alacritty](https://github.com/alacritty/alacritty) |
| Other Rust crates used by COSMIC Terminal | Text shaping, fonts, GPU drawing, Wayland | Various, mostly MIT and Apache-2.0 | downloaded by `cargo` at the versions in `Cargo.lock` | [crates.io](https://crates.io), or the Git repository named in each crate's `source` entry in COSMIC Terminal's [`Cargo.lock`](https://github.com/pop-os/cosmic-term/blob/699ac42384b917029082d45a01a9261a4ba75c45/Cargo.lock) (for example `cosmic-files` and libcosmic) |
| Lapin UX | The desktop this terminal is made for; it does not install Terminal | GPL-3.0-only | not part of this package | [znraznra/lapin-ux](https://github.com/znraznra/lapin-ux) |

Lapin Terminal was first built on Alacritty v0.17.0 itself, from 30 November to
7 December 2026.

## Trademarks

Microsoft, Windows, Fluent and Selawik are trademarks of Microsoft. COSMIC is a
trademark of System76. Alacritty is the name of the upstream project. Lapin
Terminal is an independent open-source project and is not affiliated with,
sponsored or endorsed by Microsoft, System76, the Alacritty project or any other
trademark owner. It ships no Microsoft logos, artwork or proprietary fonts.
