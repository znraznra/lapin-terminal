# Contributing to Lapin Terminal

Thanks for wanting to help. Lapin Terminal is the optional terminal for [Lapin UX](https://github.com/znraznra/lapin-ux), a desktop for people who just want things to work. You don't have to write code to make it better. Testing it and telling us what broke is just as valuable.

Please read the [Code of Conduct](CODE_OF_CONDUCT.md) first. Security problems follow the [Security Policy](SECURITY.md), not a public issue.

## Ways to help

- **Test it on your own computer** and report what doesn't work. Much of it can only be checked on a real display. The [testing guide](TESTING.md) lists what still needs a look.
- **Fix or improve the docs**: the README, the files in [`docs/`](docs/), the testing guide.
- **Pick up a bug or a feature** from the [issue list](https://github.com/znraznra/lapin-terminal/issues).
- **Help others** by answering questions in [Discussions](https://github.com/znraznra/lapin-terminal/discussions).

## Reporting a bug

1. Check the [open issues](https://github.com/znraznra/lapin-terminal/issues) first. If it's there, add what you know to it.
2. Otherwise open a new issue with the **Bug report** template.
3. Tell us how you ran it, which shell and programs were running, and what you did before the problem appeared.
4. Attach the log file `dev.lapinux.Terminal-*.log` from `/tmp` if there is one.

If you're not sure whether it's a bug, ask in Discussions.

## Suggesting a feature

Open an issue with the **Feature request** template. Say what you were trying to do and where it got in the way, not only the feature you'd like. A few things are left out on purpose, so check the "Not planned" part of the [roadmap](docs/ROADMAP.md) first.

For anything big, please talk to us in an issue before you spend time on it.

## Sending a change

You'll need Arch Linux (or an Arch-based system), Rust, and a little patience: the first build takes a while.

Terminal is COSMIC Terminal plus a patch set, not a copy of its source. Changes are patches in `packaging/lapin-ux-terminal/`. Rebuild the patched tree as described in [docs/technical/terminal.md](docs/technical/terminal.md), change it there, and regenerate the patches from that tree. Regenerating from an old checkout silently drops later fixes.

1. Fork the repository and make a branch.
2. Rebuild the patched tree at the pinned commit and try your change.
3. Run `cargo clippy --all-targets` and `cargo test` in that tree.
4. Open a pull request and fill in the template.

### Rules that protect other people's computers

Please read [CLAUDE.md](CLAUDE.md) in full before changing anything. It is written for both people and AI assistants.

- **Terminal writes only its own folders.** Its settings live in `~/.config/cosmic/dev.lapinux.Terminal`. It must not read or change a user's own COSMIC Terminal or Alacritty setup, and must not change shared COSMIC or GTK settings or `mimeapps.list`. Reading the desktop's light or dark theme is allowed, so Terminal can follow it.
- **Lapin looks stay behind the Lapin session gate.** Outside a Lapin session it behaves like stock COSMIC Terminal under its own names.
- **No network access.** Terminal makes no network connections of its own.

### Before you open the pull request

- The patches apply to the pinned commit with `git am`, and `git diff packaging/` shows only the change you meant to make.
- `cd packaging/arch && makepkg -f` builds from a clean folder.
- You tried the change, and you say how in the pull request.
- Screenshots are attached for anything people can see.
- The docs are updated: the README if it's something users notice, and [`docs/TECHNICAL.md`](docs/TECHNICAL.md) with the details in the file for its area under `docs/technical/`.

### Words matter

Lapin UX is described as a desktop you already know how to use, with a zero learning curve. In the README, docs, package descriptions, on-screen text and commit messages, describe what the thing does and don't compare it to another operating system or its version names. Call the key the **Super** key. [CLAUDE.md](CLAUDE.md) lists the few exceptions, such as third-party credits.

### Commits and issues

- Write the commit message in plain words: what changed and why.
- Refer to the issue with `Refs #123`, not `Fixes #123`. Bugs here are closed only after someone confirms the fix on real hardware.
- Keep one change per pull request where you can. Small ones are reviewed faster.

## Licence

Lapin Terminal's own files are MIT, see [LICENSE](LICENSE). COSMIC Terminal is GPL-3.0-only, so the patches in `packaging/lapin-ux-terminal/` and the built program are GPL-3.0-only. By sending a change you agree that it is released under the licence of the code it changes. Third-party assets keep their own licences, listed in [CREDITS.md](CREDITS.md). Please don't add anything you don't have the right to share, and don't add Microsoft logos, artwork or proprietary fonts.

## Questions

Ask in [Discussions](https://github.com/znraznra/lapin-terminal/discussions). No question is too basic.
