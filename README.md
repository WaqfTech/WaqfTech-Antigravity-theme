# WaqfTech Theme for Antigravity

Install WaqfTech Theme to give Antigravity a dark navy-and-lime palette with an offline WaqfTech emblem and rotating Arabic dhikr reminders on Home and Chat.

![WaqfTech Dark Home and Chat preview](docs/preview.png)

## Install and apply

Clone the repo into your Antigravity global plugins directory:

macOS / Linux:

```bash
git clone https://github.com/WaqfTech/WaqfTech-Antigravity-theme.git ~/.gemini/config/plugins/waqftech-theme
```

Windows (PowerShell):

```powershell
git clone https://github.com/WaqfTech/WaqfTech-Antigravity-theme.git "$env:USERPROFILE\.gemini\config\plugins\waqftech-theme"
```

Open Customizations > Plugins > WaqfTech Theme, then click Apply under Themes. Switch or revert anytime under Settings > Appearance > Preset.

## Readable dark palette

- Surface colors use navy `#081d28`, sidebar `#06161f`, and cards `#113040`, paired with lime `#b9f34c` primary accents and cyan `#67e8f9` links.
- Checked WCAG AA pairs pass: body text `#eaf3f7` on `#081d28` (`15.34:1`), button ink `#081d28` on `#b9f34c` (`13.14:1`), links (`11.91:1`), and comments `#7fa0b0` on cards (`4.97:1`).
- Includes 18 syntax highlighting overrides in `themes/waqftech-dark.json` tuned to the same palette.

## Offline dhikr companion

- Embeds the WaqfTech emblem inside a rotating 33-bead tasbeeh ring with zero external requests (`home-waqf.svg`: 20,531 B, `chat-waqf.svg`: 20,086 B).
- Places Home centered above the greeting and Chat compactly above the composer's right edge, clear of top message lines.
- Cycles 7 phrases over 42 seconds: `استغفر الله`, `سبحان الله`, `الحمد لله`, `الله أكبر`, `لا إله إلا الله`, `لا حول ولا قوة إلا بالله`, and `اللهم صل على محمد`.
- Honors `prefers-reduced-motion: reduce` by pausing motion and keeping `استغفر الله` visible.

## Customization

- Edit `themes/waqftech-dark.json` to tune colors, syntax overrides, or wallpaper opacity.
- Edit `assets/home-waqf.svg` or `assets/chat-waqf.svg` to adjust phrases, timing, or placement.
- Plugin changes reload automatically without reinstalling.

## Limits to know

- Partial sync: only the 5 core seeds (`background`, `foreground`, `primary`, `primaryForeground`, and `codeForeground`) enter synced custom theme seeds; syntax overrides and SVG wallpapers stay local.
- Local fonts: Arabic text uses `Tajawal`, `Noto Sans Arabic`, or `Amiri`, then falls back to your system font.
- Dark mode only: version `0.1.0` ships `WaqfTech Dark` without a paired light preset.

## License

هذا العمل هو وَقْفٌ لله تعالى تحت شروط رُخصة وَقْف الرَّقْمِيَّة العامَّة - الإصدار الأول: وَقْفٌ خَيْرِيٌّ مَحْفُوظٌ بالإِسْنَادِ (WaqfDPL-Khayri-Mahfudh 1.0).
للاطلاع على نص الرخصة وشرحها: https://waqftech.org/license

This work is an endowment (waqf) dedicated to God Almighty under the terms of the Waqf Digital Public License - Version 1.0: Preserved Charitable Waqf by Attribution (WaqfDPL-Khayri-Mahfudh 1.0).
Full license text and guide: https://waqftech.org/en/license

Copyright (c) 2026 WaqfTech. See [LICENSE.md](LICENSE.md) for the authoritative Arabic legal text, [LICENSE.en.md](LICENSE.en.md) for the English translation, and [WAQF-DPL.jsonc](WAQF-DPL.jsonc) for the machine-readable manifest.
