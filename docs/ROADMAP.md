# Roadmap

[Back to the README](../README.md) · [Technical reference](TECHNICAL.md) · [Work log](WORKLOG.md)

Terminal is new. Today it is COSMIC Terminal under Lapin's own names, with the Lapin look (title bar, tabs, menu, Settings, About) and a sheet that asks before pasting text with a line break. COSMIC Terminal already brings split panes, profiles, colour schemes, search and a right-click menu.

## Next

- **Retest on real hardware**: everything visible, using the list in [TESTING.md](../TESTING.md).
- **New tabs open in the current tab's folder.**
- **Tabs that size to their title**, between 140 and 220 pixels wide, as in the prototype. Today every tab is 200 pixels.
- **Move the pin to epoch-1.12.0**, in its own pull request.

## Waiting for a real display

Everything visible needs a check on a real session. The list is in [TESTING.md](../TESTING.md).

## Not planned

- COSMIC Terminal's or Alacritty's own settings (`com.system76.CosmicTerm`, `~/.config/alacritty`, `~/.alacritty.toml`). Terminal keeps its own.
- Changing a shared desktop setting, or setting itself as the default terminal. That stays a choice of the user.
