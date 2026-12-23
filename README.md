# SigmaOS-theme-generic

Generic SigmaOS desktop theme with neutral grey palette.

## Overview

Provides a complete desktop theming solution for SigmaOS with neutral, professional aesthetics inspired by Arch/SigmaOS. Includes configurations for Hyprland, Waybar, GTK, terminals, icons, cursors, and wallpapers.

## Components

- **Hyprland**: Window manager configuration with neutral colors
- **Waybar**: Status bar styling with subtle transparency
- **GTK 3.0/4.0**: Application theming for GTK-based apps
- **Icons**: Papirus-Dark based icon theme
- **Cursors**: Bibata-Modern-Classic cursor theme
- **Wallpapers**: Gradient background configuration
- **Terminals**: Foot and Alacritty color schemes

## Installation

```bash
./tools-sigmaos.sh install
```

## Usage

Apply the theme using `sigmaos-theme`:

```bash
sigmaos-theme apply generic
```

## Color Palette

- **Background**: `#2A2A2A` (dark grey)
- **Foreground**: `#D0D0D0` (light grey)
- **Accent**: `#88C0D0` (muted blue)
- **Selection**: `#4C566A` (medium grey)

## What's next

- Declared next milestone: Integration with system profile
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-theme-arch](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-arch) — Arch-specific theme
- [SigmaOS-theme-debian](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-debian) — Debian-specific theme
- [SigmaOS-theme](https://github.com/AaryanSinghChauhan09/SigmaOS-theme) — Theme manager
