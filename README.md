# Leaf it Alone VR

**Beta 0.6.0** · Unofficial OpenXR mod for Windows x64 · [Deutsch](README.de.md)

[**Download the VR mod**](https://github.com/WyldBitLabs/Leaf-it-Alone-VR/releases/tag/v0.6.0) · [Game on Steam](https://store.steampowered.com/app/3981100/) · [Installation](#installation) · [Touch controls](#touch-controls)

| Garden | Petal sorting | Crossbow |
|:---:|:---:|:---:|
| [![Leaf blower in the garden](garden.png)](garden.png) | [![Moving a red petal to its bowl](petals.png)](petals.png) | [![Aiming at a castle target](crossbow.png)](crossbow.png) |

*Single-eye views from the game. Click an image to enlarge it.*

## Features

- **3D minigames.** Petal sorting, Memory, the sliding puzzle and mosaics have all been adapted for VR.
- **Animated hands.** Both gloves follow your controllers. Fingers respond to the trigger and grip. You can hide the hand holding a tool.
- **Free look.** Control the rake, leaf blower and crossbow with your right hand while looking around.
- **Aim assist.** Color cues help you collect leaves. Tools in the shed are easier to target before buying.
- **VR menu.** Customize movement, hand position, the pointer and individual HUD elements in the game.
- **Tractor controls.** Steer with the left stick and use the grips to accelerate, brake and reverse.

## Updates

- **0.6.0** – Your view turns with the tractor in Sakura while you look around freely. You can now pause and dismount from the seat.
- **0.5.2** – Improved pointer accuracy along edges and under shelves. The glove stays aligned with your controller.
- **0.5.1** – Fixed a cause of visual stutter during head movements in menus and in the game.
- **0.4.0–0.5.0** – Converted four minigames to 3D and added a visible crossbow with an aiming dot in VR.
- **0.3.x** – Added a VR menu with live preview, HUD toggles and prompts for emptying and tying bags. Adjusted tool grips and fixed eye height after crouching.
- **0.2.x** – Added direct Steam launch, new gloves with animated fingers and aim assist in the shed.
- **0.1.x** – Started with stereo VR, head tracking and Touch controls. Version 0.1.1 added visible left and right hands and a pointer you can calibrate.

## Installation

You need the Steam version of **Leaf it Alone** (v1.1.12), a PC VR headset, an active OpenXR runtime and tracked controllers. The controls below use Quest Touch.

1. Close the game. In Steam, right-click **Leaf it Alone → Manage → Browse local files**.
2. Download **LeafItAloneVR-0.6.0-Windows-x64.zip** under [Release assets](https://github.com/WyldBitLabs/Leaf-it-Alone-VR/releases/tag/v0.6.0). GitHub’s automatic *Source code* archives contain the project page and pictures.
3. Extract the ZIP contents directly beside `Leaf it Alone.exe`. You should see `winhttp.dll`, `doorstop_config.ini` and the `LeafVR` folder next to the game. If another loader or a file with the same name is present, resolve the conflict before extracting.
4. Connect your headset to the PC, for example via Virtual Desktop. Click **Play** in Steam. No special launch options are needed. Keep the game window in focus. If the headset connects late, press **F9** to retry.

## Touch controls

| Action | Control |
|---|---|
| Walk / turn | Left stick / right stick |
| Recenter | Click both sticks together |
| Collect leaves | Point with the right hand and tap the right trigger when leaves light up |
| Inspect a tool in the shed | Tap the right trigger when the ring turns gold. Press B to go back |
| Switch tools | Right grip |
| Rake / blow | Hold the right trigger and move the tool |
| Empty the bag | Aim at the bin and hold the right trigger until the counter reaches zero |
| Tie a full bag | Hold the left trigger once this ability unlocks |
| Crouch / journal | X after unlocking crouch / Y |
| Petals / mosaic | Hold the right trigger to pick up a piece and release when the ring turns green |
| Memory / sliding puzzle | Point at a card or tile and tap the right trigger |
| Leave a board | B |
| Crossbow | Hold the right trigger to draw and release to shoot |
| Pause on foot | Left grip |
| Steer the tractor | Move the left stick left or right |
| Accelerate / brake | Right grip / left grip. Hold the left grip to reverse |
| Pause / dismount on the tractor | A / B |
| Navigate menus | Left stick, A or right trigger to confirm, B to go back |

**Align the pointer** by looking and pointing at the same spot about two metres away. Hold the right stick button alone for one second. F5 resets the aim.

**VR settings** are available from the pause menu. Press X to open the settings and cycle tabs. Move the left stick up or down to select, left or right to adjust. Hold Y for a preview and press B to return. Eye height and render scale are adjustable here too.

## Updating, desktop play and removal

Close the game first. Keep `LeafVR/VR-Settings.json` and `LeafVR/LeafVR-aim.txt` if you want to retain your preferences and calibration. Move only the files supplied by the previous mod out of the game folder before installing the new ZIP. Leave unrelated files in place. If you used the old 0.1.x launcher, remove its VR launch line from Steam and keep your other options.

For desktop play set `enabled = false` under `[General]` in `doorstop_config.ini`. Set it back to `true` for VR. To uninstall, remove only this mod’s `winhttp.dll`, `doorstop_config.ini` and `LeafVR` files.

## Credits and distribution

Thanks to [King-EJ’s Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) and Astien for the OpenXR bridge. The ZIP includes UnityDoorstop, the .NET runtime and WebXR hand models. See `LeafVR/licenses/NOTICES.txt` for credits, licenses and loader source. Keep all notices with the package. Redistribution is free of charge and non-commercial only. The game is sold separately.
