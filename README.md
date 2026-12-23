# SigmaOS-theme-arch

Arch-inspired SigmaOS desktop theme with blue accent colors.

## Overview

Provides a complete desktop theming solution for SigmaOS with Arch-inspired aesthetics. Includes configurations for Hyprland, Waybar, GTK, terminals, icons, cursors, and wallpapers.

## Components

- **Hyprland**: Window manager configuration with Arch colors
- **Waybar**: Status bar styling with blue accents
- **GTK 3.0/4.0**: Application theming for GTK-based apps
- **Icons**: Papirus-Dark based icon theme
- **Cursors**: Bibata-Modern-Amber cursor theme
- **Wallpapers**: Blue gradient background configuration
- **Terminals**: Foot and Alacritty color schemes

## Installation

```bash
./tools-sigmaos.sh install
```

## Usage

Apply the theme using `sigmaos-theme`:

```bash
sigmaos-theme apply arch
```

## Color Palette

- **Background**: `#1C1C1C` (dark grey)
- **Foreground**: `#D0D0D0` (light grey)
- **Accent**: `#81A1C1` (muted blue)
- **Selection**: `#4C566A` (medium grey)

## What's next

- Declared next milestone: Integration with system profile
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-theme-generic](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-generic) — Generic theme
- [SigmaOS-theme-debian](https://github.com/AaryanSinghChauhan09/SigmaOS-theme-debian) — Debian-specific theme
- [SigmaOS-theme](https://github.com/AaryanSinghChauhan09/SigmaOS-theme) — Theme manager
