<div align="center">

# 🌴 Vice City for Discord Phoenix

**Bring the Vice City atmosphere to Discord's native Rust client.**

An unofficial theme inspired by Discord's Vice City, featuring sunset colors, hot pink accents and Light & Dark variants.

![Equicord-2](https://img.shields.io/badge/Equicord--2-Phoenix-ff4785?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows-5865F2?style=flat-square)
![Theme](https://img.shields.io/badge/Theme-Vice%20City-ff8c69?style=flat-square)

[Previews](#previews) · [Themes](#themes) · [Installation](#installation) · [Troubleshooting](#troubleshooting)

</div>

---

## Previews

| Server view | Theme settings |
| :---: | :---: |
| ![Server view](preview/server.png) | ![Theme settings](preview/settings.png) |

> Preview screenshots have been edited. Names, messages, servers and avatars are placeholders.

## Themes

| Theme | CSS file | Description |
| :--- | :--- | :--- |
| **Vice City** | [Download CSS](https://raw.githubusercontent.com/uWaazy/vice-city-phoenix/main/themes/equicord-2/ViceCity.theme.css) | Main theme, used on Equicord-2 for Windows. |
| **Vice City Light** | [Download CSS](https://raw.githubusercontent.com/uWaazy/vice-city-phoenix/main/themes/equicord-2/variants/ViceCity-Light.theme.css) | Lighter sunset-inspired variant. |
| **Vice City Dark** | [Download CSS](https://raw.githubusercontent.com/uWaazy/vice-city-phoenix/main/themes/equicord-2/variants/ViceCity-Dark.theme.css) | Near-black background with hot pink accents. Latest colors are untested. |
| **Vice City Plum** | [Download CSS](https://raw.githubusercontent.com/uWaazy/vice-city-phoenix/main/themes/equicord-2/variants/ViceCity-Plum.theme.css) | Flat deep plum and pink, without the gradient. |
| **Vice City for oncord** | [Download CSS](https://raw.githubusercontent.com/uWaazy/vice-city-phoenix/main/themes/oncord/ViceCity-oncord.theme.css) | Experimental, untested version for oncord. |

## Compatibility

| Client | Status |
| :--- | :--- |
| Equicord-2 (Windows) | 🟢 Main theme used on this client |
| oncord | 🟡 Untested |
| Vencord | ⚪ Awaiting official Phoenix support |

## Installation

1. Choose a theme from the [Themes](#themes) section.
2. Save the linked `.css` file to your client's themes folder.
3. Reload your themes in the client.
4. Enable your preferred Vice City theme.

> [!IMPORTANT]
> Enable only **one Vice City theme at a time**.

## Troubleshooting

If Discord closes unexpectedly after enabling the theme in Equicord-2 on Windows:

1. Press `Win + R`.
2. Open the following directory:

   ```text
   %LOCALAPPDATA%\Equicord\themes
   ```

3. Add `.off` to the end of the affected theme's filename, for example:

   ```text
   ViceCity.theme.css.off
   ```

4. Reopen Discord.

## Disclaimer

This is an unofficial fan project and is not affiliated with, endorsed by or sponsored by Discord or Rockstar Games.

Client modifications are against Discord's Terms of Service. Use at your own discretion.
