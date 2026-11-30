# Mortal Kombat X — Dark Raiden Red Lightning Mod
<img width="1920" height="1080" alt="изображение" src="https://github.com/user-attachments/assets/56eb7994-4738-4066-80fe-be32d5ca8d0d" />
<img width="1920" height="1080" alt="изображение" src="https://github.com/user-attachments/assets/bb672489-7443-4e1e-b433-4f0e18f415bc" />

Shader-based lightning recolor for Raiden in **Mortal Kombat X (PC)** via 3Dmigoto. Turns Raiden's default blue lightning into crimson red in the style of Dark Raiden from MK11.

## Features
- **100% Online Safe & Zero Input Lag** — purely shader-level rendering tweak (`3Dmigoto`), does not modify game archives or `MK10.exe` (no desyncs).
- **On-the-Fly Toggle (`F9`)** — starts **OFF** by default on game launch (vanilla blue). Press **`F9`** anytime during a match or menu to toggle red lightning ON/OFF.
- **Partial Isolation** — preserves stage lighting on most arenas, though shared blue particle shaders on a few characters (e.g., Hish-Qu-Ten Predator's laser or Jacqui's tech effects) may also be affected while toggled ON.

## Installation
1. Download `MKX_DarkRaiden_RedLightning.zip` from **[Releases](../../releases)** and extract the `Binaries` folder into your `MK10` root directory (`...\SteamLibrary\steamapps\common\MK10\`).
2. **ReShade Users:** If you already have ReShade installed as `d3d11.dll`, rename ReShade's DLL to `dxgi.dll` first.

## Steam Overlay Troubleshooting (Optional)
For most users (including those using the 60 FPS Menu/Cutscenes mod), the Steam Overlay (`Shift + Tab`) works out of the box with `d3d11.dll`.  
If your Steam Overlay stops opening due to conflicts with other ASI mods and you already have `dinput8.dll` in `MK10\Binaries\Retail`:
- Rename **`d3d11.dll`** from this mod to **`3dmigoto.asi`** (or **`z_3dmigoto.asi`**).

## Controls
- **`F9`** — Toggle red lightning ON/OFF (rebindable at the bottom of `MK10\Binaries\Retail\d3dx.ini` under `[KeyToggleDarkRaiden]`).
