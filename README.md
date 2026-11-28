# Pixie SDDM

A clean, modern, and minimal SDDM theme inspired by Google Pixel UI and Material Design 3. Supports both the latest **Qt6** engine and legacy **Qt5** systems.

## Features

- **Pixel Aesthetic:** Clean typography and a unique two-tone stacked clock.
- **Material You Dynamic Colors:** Intelligent color extraction that samples your wallpaper for UI accents.
- **Next-Gen Blur:** High-performance Gaussian blur (Qt6) and custom shader blur (Qt5).
- **Universal Circle Avatar:** A bulletproof, anti-aliased circular profile mask that works on all systems.
- **Material Design 3:** Dark card UI with smooth interactions and responsive dropdowns.
- **Keyboard Navigation:** Full support for navigating menus with arrows and `Enter`.

---

## 1. Prerequisites (Essential)

Before installing, ensure you have the required modules for your system version to avoid a black screen:

```bash

# Fedora:
sudo dnf install qt6-qtdeclarative qt6-qtsvg
```

## 2. Installation

Pixie SDDM automatically detects your system and installs the correct version.

```bash
git clone https://github.com/theamazingbman/pixie-sddm.git
cd pixie-sddm
chmod +x install.sh
sed -i 's/\r$//' install.sh
sudo ./install.sh
```

### Optional: Manual Install
1. Copy the folder to SDDM themes directory:
   `sudo cp -r pixie-sddm /usr/share/sddm/themes/pixie`
2. Set the theme in `/etc/sddm.conf`:
   ```ini
   [Theme]
   Current=pixie
   ```

### Customization
Edit `theme.conf` or replace assets in `assets/`:
- **Wallpaper:** Replace `assets/background.jpg`.
- **Avatar:** Replace `assets/avatar.jpg`.
- **Dynamic Colors:**
  - `autoColor=true` (Default): Automatically extracts a Material You accent color from your wallpaper.
  - `autoColor=false`: Disables extraction and strictly uses the `accentColor` you set in `theme.conf`.
- **Background Colors:** Change `backgroundColor` in `theme.conf`. The login card, input fields, and borders will automatically generate lighter variants to match.
- **Clock Format:** Set `use24HourClock=false` in `theme.conf` to switch to a 12-hour clock, or `use24HourClock=true` for 24-hour.

## Credits

- **Original Author:** [xCaptaiN09](https://github.com/xCaptaiN09)
- **Design:** Inspired by Google Pixel and MD3.
- **Font:** Flex Rounded & Material Design Icons (included).
