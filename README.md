# WaqfTech Theme for Antigravity

A standalone dark UI theme plugin inspired by [waqftech.org](https://waqftech.org). It pairs a deep navy base (`#081d28`) with lime accents (`#b9f34c`), cyan links (`#67e8f9`), the official WaqfTech emblem, and a rotating Arabic dhikr reminder on Home and Chat.

![WaqfTech Dark Home and Chat preview](docs/preview.png)

## Features

- Deep navy `#081d28` background, `#06161f` sidebar, `#113040` cards, and `#b9f34c` primary accents.
- WCAG AA checked contrast across body text, buttons, links, status tokens, and comments.
- 18 custom syntax highlighting tokens matched to the palette.
- Animated SVG companions on Home (centered above the greeting) and Chat (compact badge above the composer's right edge).
- Inline WaqfTech emblem inside a slowly rotating 33-bead tasbeeh ring (no external requests required).
- 42-second loop cycling through 7 phrases: `استغفر الله`, `سبحان الله`, `الحمد لله`, `الله أكبر`, `لا إله إلا الله`, `لا حول ولا قوة إلا بالله`, and `اللهم صل على محمد`.
- Honors `prefers-reduced-motion: reduce` by stopping animation and keeping `استغفر الله` visible.

## Install

Clone this repository into your Antigravity global plugins directory:

macOS / Linux:

```bash
git clone https://github.com/WaqfTech/WaqfTech-Antigravity-theme.git ~/.gemini/config/plugins/waqftech-theme
```

Windows (PowerShell):

```powershell
git clone https://github.com/WaqfTech/WaqfTech-Antigravity-theme.git "$env:USERPROFILE\.gemini\config\plugins\waqftech-theme"
```

Then open Customizations > Plugins, open WaqfTech Theme, and click Apply under Themes. Switch or revert anytime under Settings > Appearance > Preset.

## Notes

- Arabic text uses local fonts (`Tajawal`, `Noto Sans Arabic`, `Amiri`, then system fallback).
- Only the 5 core theme seeds sync across devices; syntax tokens and SVG wallpapers stay local inside the plugin folder.
- Edit `themes/waqftech-dark.json` or the SVG files under `assets/` to customize colors, opacity, or phrases.
