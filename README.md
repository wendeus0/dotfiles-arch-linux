# dotfiles-arch-linux

My personal dotfiles for Arch Linux with **Hyprland** on Wayland, using a **Gruvbox** color scheme.

## 📸 Setup

- **WM:** [Hyprland](https://hyprland.org/) (Wayland tiling compositor)
- **Bar:** [Waybar](https://github.com/Alexays/Waybar)
- **Terminal:** [Kitty](https://sw.kovidgoyal.net/kitty/)
- **Launcher:** [Rofi](https://github.com/davatorium/rofi)
- **Notifications:** [Dunst](https://dunst-project.org/)
- **PDF Viewer:** [Zathura](https://pwmt.org/projects/zathura/)
- **Wallpaper:** [Hyprpaper](https://github.com/hyprwm/hyprpaper)
- **Lock Screen:** [Hyprlock](https://github.com/hyprwm/hyprlock)
- **Screenshots:** [Hyprshot](https://github.com/Gustash/Hyprshot)
- **Shell:** Bash
- **Color Scheme:** [Gruvbox](https://github.com/morhetz/gruvbox)

## 🖥️ Monitors

| Monitor | Resolution | Refresh Rate |
|---------|-----------|-------------|
| DP-3    | 2560×1440 | ~100Hz      |
| HDMI-A-1| 1920×1080 | ~75Hz       |

## 📁 Structure

```
dotfiles-arch-linux/
├── hypr/           # Hyprland, Hyprlock, Hyprpaper configs + wallpapers
├── waybar/         # Waybar config & CSS styles
├── kitty/          # Kitty terminal config
├── rofi/           # Rofi launcher theme
├── dunst/          # Dunst notification config
├── zathura/        # Zathura PDF viewer config
├── .bashrc         # Bash config with aliases and custom prompt
└── install_dotfiles.sh  # Symlink installer script
```

## ⚡ Installation

> **Warning:** This will overwrite existing configs. Back up yours first.

```bash
git clone https://github.com/wendeus0/dotfiles-arch-linux.git ~/dotfiles
cd ~/dotfiles
bash install_dotfiles.sh
```

The install script creates symlinks from `~/.config/<tool>` and `~/.bashrc` to this repo.

## ⌨️ Keybindings

| Key | Action |
|-----|--------|
| `Super + T` | Open terminal (Kitty) |
| `Super + D` | App launcher (Rofi) |
| `Super + E` | File manager (Thunar) |
| `Super + Q` | Close window |
| `Super + V` | Toggle floating |
| `Super + F` | Fullscreen |
| `Super + ↑` | Lock screen (Hyprlock) |
| `Super + H/J/K/L` | Move focus |
| `Super + 1-0` | Switch workspace |
| `Super + Shift + 1-0` | Move window to workspace |
| `Super + END` | Restart Waybar |
| `F8` | Screenshot (full output) |
| `F9` | Screenshot (region) |

## 📦 Dependencies

```bash
# Core
pacman -S hyprland waybar kitty rofi dunst zathura hyprpaper hyprlock

# Utilities
pacman -S thunar eza neovim playerctl brightnessctl wireplumber

# AUR
yay -S hyprshot hyprpolkitagent
```

## License

MIT
