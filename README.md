# Doré — Omarchy theme

A charcoal and stone-grey Omarchy theme inspired by Doré's Inferno engravings. The palette, GTK4/libadwaita surfaces, wallpapers, and folder icons are tuned to the same monochrome look.

![Doré theme preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/merfiDEV/omarchy-dore-theme.git
```

### Grey Files window

Omarchy applies the theme palette to its supported apps. To apply the included GTK4 colors to Files, link the generated stylesheet once:

```bash
mkdir -p ~/.config/gtk-4.0
ln -sfn ~/.local/state/omarchy/current/theme/gtk.css ~/.config/gtk-4.0/gtk.css
```

### Grey folder icons

Install the included Yaru-based grayscale folder icons and select them:

```bash
mkdir -p ~/.local/share/icons
cp -a ~/.local/state/omarchy/current/theme/icons/Dore-Gray ~/.local/share/icons/
gsettings set org.gnome.desktop.interface icon-theme Dore-Gray
```

Close and reopen Files to reload the stylesheet and icons.

The six supplied backgrounds are in `backgrounds/` and cycle with Omarchy's background controls. `preview.png` uses the first background as the theme preview.

## Credits

The backgrounds were supplied by the theme author and are Doré-inspired Inferno artwork. The grayscale folder icons are adapted from Ubuntu's Yaru icon theme.
