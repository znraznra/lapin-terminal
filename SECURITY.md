# Security Policy

Lapin Terminal runs the shell and programs you choose, reads and writes the clipboard, and opens a local socket for its own windows. Security problems matter here too. Thank you for helping keep it safe.

## Supported versions

Lapin Terminal is still a preview, and only the latest code is supported.

| Version | Supported |
|---|---|
| `main` branch (what `makepkg` builds from) | Yes |
| Older commits and older installed builds | No: update with `git pull` and build again |

Fixes go into `main`; there are no separate release branches yet.

## Report a vulnerability

**Please don't open a public issue for a security problem.** Report it privately:

1. Open the repository's **Security** tab.
2. Choose **Report a vulnerability**.
3. Describe what you found. Only the maintainer can see the report.

Helpful details:
- what is affected (for example the clipboard, escape sequences, the IPC socket, the config file, a patch)
- the steps to reproduce it, or a short proof of concept
- what an attacker could do with it, and what they need first (a local account, a malicious program or file output)
- your build (the commit shown by `git log -1` in the folder you built from) and your Linux distribution

A partial report is fine. Send what you have, and add to it later.

## What to expect

Lapin Terminal is maintained by volunteers, so these are goals, not guarantees:

- A first reply within **7 days**.
- A status update within **14 days**, saying whether it is confirmed and how serious we think it is.
- A fix for serious problems as soon as it can be made safely. Smaller ones may wait for the next round of work.
- Credit in the fix notes if you want it. Say so in your report, or ask to stay anonymous.

There is no bug bounty.

Please give us reasonable time to fix a problem before telling anyone else. We will keep you informed, and we will tell you when it is safe to publish.

## What counts

These parts handle data from outside the terminal, so reports about them are especially welcome:

- output from a program that makes the terminal read, write or run something it should not (escape sequences, clipboard, title or hyperlink handling)
- the **IPC socket** `dev.lapinux.Terminal-*`: a way for another local user or program to run commands in a window
- the **config file** in `~/.config/dev.lapinux.Terminal`, for example its import or shell settings reaching files they shouldn't
- the **patches** in `packaging/lapin-ux-terminal/`: a change that weakens something COSMIC Terminal protects, or lets pasted text run without the paste sheet inside a Lapin session
- the **package build**: a way to make `makepkg` run or publish something other than the pinned COSMIC Terminal commit and these patches

## What doesn't

- Problems in software Terminal is built on, such as COSMIC Terminal itself, libcosmic, Alacritty's terminal library, their Rust crates, or your shell. Please report those to their own projects. If Terminal makes the problem worse, tell us as well.
- Things that need you to already have full administrator (root) access.
- Missing "hardening" with no way to exploit it.
- Everyday bugs, crashes and look problems that aren't a security risk. Please use the normal [issue tracker](https://github.com/znraznra/lapin-terminal/issues) for those.

## Acting in good faith

If you look for problems carefully and follow this policy (test only on your own machines, don't touch other people's data, don't disrupt other people's use, and report privately), we will treat it as help, not as an attack, and we won't pursue it.

## Staying safe while it's a preview

- Build and install from this repository only.
- Keep your system updated.
- Don't paste commands from people you don't trust into any terminal.
