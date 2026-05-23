# Cheat Panel

Cheat Panel is a BepInEx plugin for **Global Rescue** by Suchti On Tour.

It adds a small in-game cheat overlay for quickly adding money, research points, XP/trophies, and refilling staff needs.

## Info

[Suchti Mod Manager](https://github.com/SuchtiOnTour/GR_Suchti_ModManager) is recommended for changing settings in-game.

## Features

- Adds a draggable in-game cheat overlay
- Configurable hotkey to open and close the panel
- Quick buttons for adding money
- Quick buttons for adding research points
- Quick buttons for adding XP/trophies
- Staff refill button for hunger, thirst, toilet, shower, energy, and satisfaction
- Configurable button amounts
- Overlay language follows the Suchti Mod Manager language setting when available
- Falls back to English if no supported Mod Manager language is available

## Installation

1. Install BepInEx for Global Rescue.
2. Download `GR_Suchti_CheatPanel.zip` from Releases.
3. Extract the ZIP into the Global Rescue game folder.
4. The files should look like this:

```text
BepInEx/plugins/GR_Suchti_CheatPanel/GR_Suchti_CheatPanel.dll
```

## Usage

Press `F9` in-game to open or close the Cheat Panel.

The hotkey can be changed in the config file or through the Suchti Mod Manager.

## Notes

- Tested with Global Rescue `0.3.29`.
- Current version: `0.0.3`.
- Config is stored next to the DLL.
- The mod can be configured in-game with `GR_Suchti_ModManager`.
- Mod Manager metadata is provided through the GitHub meta files.
- Staff refill uses current game internals and may need an update after game patches.
- Use cheat features carefully, especially before saving.
