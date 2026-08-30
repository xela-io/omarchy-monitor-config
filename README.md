# Omarchy Monitor Configuration

Personal dual-monitor configuration for Omarchy/Hyprland:

- `DP-2`: 3840×2160 at 120 Hz, 10-bit sRGB, landscape
- `DP-1`: 2560×1440 at 120 Hz, 10-bit sRGB, portrait (270°)
- 1.25 display scale and `GDK_SCALE=1`

The portrait monitor starts at logical position `3072x0`, directly beside the
scaled 4K display.

## Installation

Back up the existing configuration before replacing it:

```bash
cp ~/.config/hypr/monitors.lua ~/.config/hypr/monitors.lua.bak
git clone https://github.com/xela-io/omarchy-monitor-config.git /tmp/omarchy-monitor-config
cp /tmp/omarchy-monitor-config/monitors.lua ~/.config/hypr/monitors.lua
hyprctl reload
hyprctl configerrors
```

Display connector names such as `DP-1` and `DP-2` depend on the GPU, driver and
cabling. Check them with `hyprctl monitors all` before using this configuration
on another machine.
