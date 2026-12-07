# Roadmap

[Back to the README](../README.md) · [Technical reference](TECHNICAL.md) · [Work log](WORKLOG.md)

Terminal is new. Today it is Alacritty under Lapin's own names. The next steps, in order:

## Next

- **Tabs and split panes**, drawn in Lapin's look and only inside a Lapin session.
- **A title bar and a menu bar** with the usual File, Edit, View and Help entries.
- **A Settings window** instead of editing `terminal.toml` by hand: font, colours, shell, scrollback.
- **Colour schemes and profiles**, including a light and a dark default that follow the desktop.
- **Right-click menu** with the usual copy and paste entries. The warning before a multi-line paste is in place.
- **Search in the scrollback** with highlighted matches.

## Waiting for a real display

Everything visible needs a check on a real session. The list is in [TESTING.md](../TESTING.md).

## Not planned

- Alacritty's own config locations (`~/.config/alacritty`, `~/.alacritty.toml`). Terminal keeps its own.
- Changing a shared desktop setting, or setting itself as the default terminal. That stays a choice of the user.
- Hide and Always on top on Wayland: Alacritty can't do them there, and no way to ask the compositor was found.
