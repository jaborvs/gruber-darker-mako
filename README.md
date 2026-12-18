# Gruber Darker for mako

A [Gruber Darker](https://github.com/blazkowolf/gruber-darker.nvim) colour theme for the [mako](https://github.com/emersion/mako) notification daemon. It only sets colours, so your layout, sounds and rules stay in your own config.

- Notifications use the `#181818` background, `#e4e4e4` text and a `#453d41` border.
- Low urgency text is dimmed to `#95a99f`.
- High urgency notifications get a red (`#f43841`) border.

## Install

```sh
mkdir -p ~/.config/mako/themes
curl -fsSL https://raw.githubusercontent.com/jaborvs/gruber-darker-mako/main/gruber-darker \
  -o ~/.config/mako/themes/gruber-darker
```

Then include it on the first lines of `~/.config/mako/config`, before any `[criteria]` section, and remove your own colour lines:

```ini
include=~/.config/mako/themes/gruber-darker
```

Run `makoctl reload` to apply it.

## Related

- [gruber-darker-foot](https://github.com/jaborvs/gruber-darker-foot): the terminal.
- [gruber-darker-sway](https://github.com/jaborvs/gruber-darker-sway): window borders and the swaybar.
- [gruber-darker-waybar](https://github.com/jaborvs/gruber-darker-waybar): Waybar.
- [gruber-darker-rofi](https://github.com/jaborvs/gruber-darker-rofi): the launcher.
- [gruber-darker-swaylock](https://github.com/jaborvs/gruber-darker-swaylock): the lock screen.
- [gruber-darker-omp](https://github.com/jaborvs/gruber-darker-omp): the omp coding agent.
- [gruber-minimal-obsidian](https://github.com/jaborvs/gruber-minimal-obsidian): a minimal Obsidian theme.
- [gruber-darker-minimal](https://github.com/jaborvs/gruber-darker-minimal): the zsh prompt.

## Credits

The palette comes from [blazkowolf/gruber-darker.nvim](https://github.com/blazkowolf/gruber-darker.nvim), based on the Emacs theme by Jason Blevins and its update by rexim. MIT licence.
