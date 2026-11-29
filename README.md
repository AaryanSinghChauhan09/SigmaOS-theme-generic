# SigmaOS-theme-generic

Generic SigmaOS desktop theme with neutral grey palette.

## Purpose

Provides a baseline theme that works across all SigmaOS installations. This is the fallback theme when distro-specific themes are not available.

## Features

- **Neutral grey palette** — Professional, unobtrusive design
- **Hyprland configuration** — Window manager theming
- **Waybar styling** — Status bar appearance
- **GTK compatibility** — Works with GTK applications

## Components

- `hyprland.conf` — Hyprland window manager configuration
- `waybar.css` — Waybar status bar styling

## Usage

This theme is automatically selected when no distro-specific theme is chosen during installation.

```bash
# Apply theme
cp -r usr/share/sigmaos/themes/generic ~/.config/sigmaos/theme
sigmaos-theme apply generic
```

## See Also

- [SigmaOS-theme-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-arch) — Arch-optimized theme
- [SigmaOS-theme-debian](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-debian) — Debian-optimized theme
- [SigmaOS-system-profile](https://github.com/AaryanSinghChauhan09/SigmaOS-system-profile) — Declarative configuration
