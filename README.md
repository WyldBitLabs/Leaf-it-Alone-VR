# Leaf it Alone VR

**Beta 0.5.2** · Unofficial OpenXR mod for Windows x64 · [Deutsch](README.de.md)

[**Download the VR mod**](https://github.com/WyldBitLabs/Leaf-it-Alone-VR/releases/tag/v0.5.2) · [Game on Steam](https://store.steampowered.com/app/3981100/) · [Installation](#installation) · [Touch controls](#touch-controls)

| Garden | Petal sorting | Crossbow |
|:---:|:---:|:---:|
| [![Leaf blower in the garden](garden.png)](garden.png) | [![Moving a red petal to its bowl](petals.png)](petals.png) | [![Aiming at a castle target](crossbow.png)](crossbow.png) |

*Single-eye views from the game. Click an image to enlarge it.*

## Features

- **3D minigames.** The castle’s petal sorting, Memory, sliding puzzle and mosaic have been adapted for VR. Use your controller to move petals into bowls, flip cards, slide tiles and place mosaic pieces.
- **Crossbow.** Aim with your right hand at the castle shooting range. How long you draw the string affects the bolt’s flight.
- **Motion controls.** Collect leaves by hand or guide the rake and blower with your right controller while looking around freely.
- **VR settings.** Choose smooth or snap turning, adjust your gloves and pointer, and show or hide individual HUD elements.

## Updates

**0.5.2**

- The pointer follows your hand more closely along posts and under shelves. Invisible barriers and your character’s body no longer pull it away from the leaves.
- Your glove stays aligned with the controller when the pointer follows an edge.

## Installation

You need the Steam version of **Leaf it Alone** (v1.1.12), a PC VR headset, an active OpenXR runtime and tracked controllers. The controls below use Quest Touch.

1. Close the game. In Steam, right-click **Leaf it Alone → Manage → Browse local files**.
2. Download **LeafItAloneVR-0.5.2-Windows-x64.zip** under [Release assets](https://github.com/WyldBitLabs/Leaf-it-Alone-VR/releases/tag/v0.5.2). GitHub’s automatic *Source code* archives contain the project page and pictures.
3. Extract the ZIP contents directly beside `Leaf it Alone.exe`. You should see `winhttp.dll`, `doorstop_config.ini` and the `LeafVR` folder next to the game. If another loader or a file with the same name is present, resolve the conflict before extracting.
4. Connect your headset to the PC, for example via Virtual Desktop. Click **Play** in Steam. No special launch options are needed. Keep the game window in focus. If the headset connects late, press **F9** to retry.

## Touch controls

| Action | Control |
|---|---|
| Walk / turn | Left stick / right stick |
| Recenter | Click both sticks together |
| Collect leaves | Point with the right hand and tap the right trigger when leaves light up |
| Switch tools | Right grip |
| Rake / blow | Hold the right trigger and move the tool |
| Empty the bag | Aim at the bin and hold the right trigger until the counter reaches zero |
| Tie a full bag | Hold the left trigger once this ability unlocks |
| Crouch / journal | X after unlocking crouch / Y |
| Petals / mosaic | Hold the right trigger to pick up a piece and release when the ring turns green |
| Memory / sliding puzzle | Point at a card or tile and tap the right trigger |
| Leave a board | B |
| Crossbow | Hold the right trigger to draw and release to shoot |
| Pause | Left grip |
| Navigate menus | Left stick, A or right trigger to confirm, B to go back |

**Align the pointer** by looking and pointing at the same spot about two metres away. Hold the right stick button alone for one second. F5 resets the aim.

**VR settings** are available from the pause menu. Press X to open the settings and cycle tabs. Move the left stick up or down to select, left or right to adjust. Hold Y for a preview and press B to return. Eye height and render scale are adjustable here too.

## Updating, desktop play and removal

Close the game first. Keep `LeafVR/VR-Settings.json` and `LeafVR/LeafVR-aim.txt` if you want to retain your preferences and calibration. Move only the files supplied by the previous mod out of the game folder before installing the new ZIP. Leave unrelated files in place. If you used the old 0.1.x launcher, remove its VR launch line from Steam and keep your other options.

For desktop play set `enabled = false` under `[General]` in `doorstop_config.ini`. Set it back to `true` for VR. To uninstall, remove only this mod’s `winhttp.dll`, `doorstop_config.ini` and `LeafVR` files.

## Credits and distribution

Thanks to [King-EJ’s Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) and Astien for the OpenXR bridge. The ZIP includes UnityDoorstop, the .NET runtime and WebXR hand models. See `LeafVR/licenses/NOTICES.txt` for credits, licenses and loader source. Keep all notices with the package. Redistribution is free of charge and non-commercial only. The game is sold separately.
