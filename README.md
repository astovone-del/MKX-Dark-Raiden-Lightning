# Dark Raiden Red Lightning Mod (Mortal Kombat X)

<img width="1920" height="1080" alt="MKXFrameLab_2026-11-24_22-48-59" src="https://github.com/user-attachments/assets/0c329296-3482-4586-8c5d-a48e0783374c" />

Shader-based lightning recolor for Raiden in Mortal Kombat X (PC) via 3Dmigoto. Turns Raiden's default blue lightning, teleports, energy waves, X-Rays, and Fatalities into deep crimson red in the style of Dark Raiden from MK11.

🔗 **Also available on Nexus Mods:** [Dark Raiden Red Lightning Mod](https://www.nexusmods.com/mortalkombatx/mods/71)

## Features

* **Complete Effect Coverage** — recolors all lightning bolts, teleports, energy waves, X-Ray sparks, and Fatality discharges.
* **On-the-Fly Toggle (F9)** — starts OFF by default on game launch (vanilla blue). Press `F9` anytime during a match or menu to toggle red lightning ON/OFF.
* **Partial Isolation** — preserves stage lighting on most arenas, though shared blue particle shaders on a few characters (e.g., Hish-Qu-Ten Predator's laser, Jacqui's tech effects, or Kung Lao's teleport) may also be affected while toggled ON.
* **100% Online Safe & Zero Input Lag** — purely shader-level rendering tweak (3Dmigoto) with all debug overlays disabled. Does not modify game archives or `MK10.exe` (no desyncs).

## Installation

1. Download `MKX_Raiden_RedLightning_1.1.zip` from [Releases](../../releases) (or [Nexus Mods](https://nexusmods.com?tab=files)) and extract the `Binaries` folder into your MK10 root directory:
   ```text
   ...\SteamLibrary\steamapps\common\MK10\
   ```
   *(Alternatively, copy the contents of `Binaries\Retail` into the folder containing `MK10.exe`).*
2. **ReShade Users:** If you already have ReShade installed as `d3d11.dll`, rename ReShade's DLL to `dxgi.dll` first.

## Troubleshooting (Optional)

* **Low FPS Fix:** If you experience a 20–30 FPS cap after installing the mod, install the **[60fps patch (mkxhook_60only.zip)](https://github.com/ermaccer/MKXHook/releases/tag/0.6.1)** by **ermaccer** (Menus/Cutscenes) or disable in-game V-Sync.
* **Steam Overlay:** For most users (including those using the 60fps patch), the Steam Overlay (`Shift + Tab`) works out of the box with `d3d11.dll`. If it stops opening due to conflicts with other ASI mods and you already have `dinput8.dll` in `MK10\Binaries\Retail`, simply rename `d3d11.dll` from this mod to `3dmigoto.asi` (or `z_3dmigoto.asi`).

## Controls & Rebinding

* **`F9`** — Toggle red lightning ON/OFF.
* To change the hotkey, open `MK10\Binaries\Retail\d3dx.ini` in Notepad, scroll to the bottom, and replace `VK_F9` with your desired key:

```ini
[KeyToggleDarkRaiden]
Key = VK_F9
type = cycle
\$active = 0,1
```

## Uninstallation

Delete the following files and folder from `MK10\Binaries\Retail\`:
* `d3d11.dll` (or `3dmigoto.asi`, if renamed)
* `d3dcompiler_46.dll`
* `d3dx.ini`
* `d3dx_user.ini` *(if present)*
* `ShaderFixes` folder

## Credits

* Built using the [3Dmigoto](https://github.com) shader injection framework.
