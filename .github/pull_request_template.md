## What changed and why

<!-- A few plain sentences. Link the issue with "Refs #123" (not "Fixes"): bugs are closed after someone checks the fix on real hardware. -->

Refs #

## How I tried it

- [ ] The patches apply at the pinned commit and `cargo clippy --all-targets` and `cargo test` pass in the patched tree
- [ ] Ran it on a real screen (say what you did and what you saw)
- [ ] Not tried on screen (docs or tooling only)

<!-- What did you click, type or run? What did you see? -->

## Screenshots

<!-- For anything people can see. Delete this section if nothing changed visually. -->

## What needs checking on real hardware

<!-- Things you can't check yourself: the real window, fractional scaling, multiple monitors, the clipboard, touch... Write "nothing" if there is nothing. -->

## Checklist

- [ ] Patches rebuilt from the pinned commit, and `git diff packaging/` shows only the intended change (CodeRabbit does not review `.patch` files)
- [ ] `makepkg -f` builds, and `shellcheck` and `desktop-file-validate` are clean
- [ ] Docs updated: the README if users will notice, and `docs/TECHNICAL.md` or the file for its area under `docs/technical/`
- [ ] My wording describes what the thing does, without comparing it to another operating system (see CONTRIBUTING.md)
- [ ] I read the [Code of Conduct](../CODE_OF_CONDUCT.md), and my change can be released under MIT (or GPL-3.0-only for the patches to COSMIC Terminal)
