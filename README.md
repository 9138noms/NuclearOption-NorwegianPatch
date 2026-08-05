# Nuclear Option — Norwegian Localization Patch

Nuclear Option Norsk (Bokmål) translation mod for BepInEx.

- ~2,844 translated entries covering UI, HUD, MFD, missions, scenarios, vehicles, weapons
- Auto-generated via Google Translate — community corrections welcome via PR or Issue
- No extra font required (Latin script)

## Requirements

- [Nuclear Option](https://store.steampowered.com/app/2230590/Nuclear_Option/) (Steam, Early Access 0.33+)
- [BepInEx 5.x](https://github.com/BepInEx/BepInEx/releases)

## Installation

1. Install BepInEx 5.x in the Nuclear Option game folder.
2. Launch the game once, then quit.
3. Download `LocalizationPatch_no.zip` from the [latest release](https://github.com/9138noms/NuclearOption-NorwegianPatch/releases/latest).
4. Unzip it and copy `BepInEx/plugins/LocalizationPatch/` into the game's `BepInEx/plugins/` folder.
5. Launch the game — Norwegian translation is applied automatically.

## One-click installer (alternative)

Prefer an exe? Grab the unified installer that supports all 9 languages:

https://github.com/9138noms/NuclearOption-LocalizationInstaller/releases/latest

## Hotkeys

- `F10` — toggle debug overlay
- `Ctrl+F10` — reload translation JSON

## Credits

- Translation: auto-generated via Google Translate
- Based on the same plugin used by the Korean, German, French, Spanish, Russian, Ukrainian, Belarusian and Portuguese patches

## Source code

This mod ships `LocalizationPatch.dll`, a BepInEx plugin. Its full source is published
at **https://github.com/9138noms/NuclearOption-LocalizationPatch** — no obfuscation, no network access, no code outside the game folder.

The same plugin binary is shared by every language patch; only the `.json` and the font
differ between them.
