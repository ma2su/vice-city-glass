# Vice City Glass

A BetterDiscord theme with a neon Vice City sunset: royal blue, violet and hot pink, frosted iOS-style glass panels, and a floating **bento** layout where every area of Discord becomes its own rounded card.

**Author:** ma2su

## Screenshots

**Friends page**
![Friends page](screenshots/friends.webp)

**Server channel**
![Server channel](screenshots/server.webp)

**Settings**
![Settings](screenshots/settings.png)

## Features

- **Bento layout**: server bar, channel list, main page and user panel are separate floating glass cards, all aligned on the same baseline.
- **Frosted glass**: translucent panels with a light blur, a soft top highlight and large rounded corners.
- **Neon palette**: blue → pink gradients on buttons, tabs, the selected channel and menus, replacing Discord's default blurple everywhere.
- **Built-in wallpaper**: a Vice City sunset illustration is embedded in the file, so it works offline with no external links.
- **iOS details**: squircle server icons and avatars, pill-shaped message box and header tabs, a small bounce on hover, gentle pop-in for menus.

## Installation

1. Download `ViceCityGlass.theme.css`.
2. Put it in your BetterDiscord themes folder:
   - Windows: `%appdata%\BetterDiscord\themes`
   - macOS: `~/Library/Application Support/BetterDiscord/themes`
   - Linux: `~/.config/BetterDiscord/themes`
3. In Discord, go to **User Settings → BetterDiscord → Themes** and enable **Vice City Glass**.

## Customization

All settings are at the top of the file, in the `:root` block.

| Variable | Default | What it does |
|---|---|---|
| `--vc-bg-image` | embedded image | Wallpaper. Use `url("https://...")` for your own image, or `none` for the plain blue → pink gradient. |
| `--vc-bg-position` | `center center` | Image framing, e.g. `70% center`. |
| `--vc-bg-tint` | `0.3` | Color tint over the wallpaper. `0` = raw image, higher = more readable text. |
| `--vc-blur` | `6px` | Glass blur. `0px` for clear glass, `12px`+ for frosted. |
| `--vc-gap` | `10px` | Space between the cards. |
| `--vc-radius` | `24px` | Corner roundness of the cards. |
| `--vc-panel-space` | `92px` | Space kept free at the bottom left for the user panel. |
| `--vc-bottom-adjust` | `0px` | Fine-tunes the bottom of the main card if it doesn't line up with the user panel (e.g. `4px` or `-4px`). |

The color palette (`--vc-blue`, `--vc-violet`, `--vc-pink`, etc.) is also at the top if you want to tweak the accents.

## Notes

- If Discord feels slow on an older machine, lower `--vc-blur`.
- Discord regularly renames its internal classes. If something looks off after a Discord update, please open an issue with a screenshot.
