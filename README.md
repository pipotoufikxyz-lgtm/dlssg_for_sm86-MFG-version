# Smooth Motion & DLSSG (MFG) for RTX 20 & RTX 30 Series

Unified repository for **Smooth Motion 2.9.0 Fix 38** (DirectX 11, DirectX 12, and Vulkan frame generation for both **RTX 20** and **RTX 30** series in a single Manager) and **DLSSG / Multi-Frame Generation (MFG)** for RTX 2000 and RTX 3000 GPUs.

**Downloads:** Check the **[Releases](../../releases)** tab for the latest packages.

---

## Smooth Motion 2.9.0 Fix 38 — Unified RTX 20 & RTX 30

One unified Manager now covers **both RTX 20 (Turing) and RTX 30 (Ampere)** GPUs — no need to install two different managers, and **no NVIDIA Profile Inspector (NVPI) setup is required**.

### What Is New in 2.9.0 Fix 38

- **No NVPI Required / Zero DRS Edits / Zero Self-Restart**: The RTX 30 runtime is rewritten from scratch in open-source C++20. It activates `NvPresent64.dll` directly in-process without writing or deleting NVIDIA DRS profiles and without killing or restarting the game process.
  - Fixes all **2.8.5 Fix 5** regressions on **Steam**, **Microsoft Store / Xbox (UWP / MSIX)**, and **Epic Games Store** games (including Ninja Gaiden Ragebound, Marvel Cosmic Invasion Demo, Decline's Drop, Windswept Demo, and Slain).
  - Never conflicts with or overwrites existing **NVIDIA Profile Inspector (NVPI)** settings.
- **Works Across NVIDIA Driver Branches**: Removes the single hardcoded Driver 621.01 SHA-256 whitelist so **Driver 616.xx, 617.42, 621.01, and newer drivers** all work out of the box.
- **DX11, DX12, Vulkan, and Emulator Support**: Direct in-process `NVP_Init_D3D` and Khronos `NVP_Init_Vulkan` layer binding plus Qt6 `< 320x240` helper-window filtering keeps **DuckStation** and **PCSX2** working cleanly alongside regular PC games.
- **Full Logical Port to RTX 20 (Turing)**: Because NVIDIA's `NvPresent64.dll` ships SM 8.0+ SASS (`HMMA.16816`, `LDGSTS`) with zero PTX fallback that Turing SM 7.5 silicon cannot run, all Fix 38 improvements are ported natively onto Turing's hardware **NVOF API 5** + **QUA2 Fix 31–38** engine:
  - Unlocked **Vulkan** interop bridge (`EnableVulkan=1` by default) for Vulkan games and emulators.
  - **HDR FP16** (`DXGI_FORMAT_R16G16B16A16_FLOAT`) and typeless backbuffer support with Reinhard luma tone-compression for optical flow while preserving full FP16 synthesis precision.
  - Qt6 multi-window viewport filtering, hybrid QPC `SourceFpsCap` frame pacer, and live `F11` toggle.
- **Zero External CRT Dependencies**: Every DLL and executable is statically linked (`/MT`) — no Visual C++ 14.40+ runtime errors or conflicts with games shipping older local `MSVCP140.dll` files.
- **Upgraded Manager and Installer**: Automatically detects RTX 20 vs RTX 30 on first launch, upgrades existing **2.8.5 Fix 4**, **2.8.5 Fix 5**, and **Fix 37** installs in place, syncs all `Manual/` drag-and-drop folders, and creates a reversible `uninstall.bat` beside each game executable.

### Feature Matrix

| Feature | RTX 30 Series (Ampere) | RTX 20 Series (Turing) |
| --- | --- | --- |
| Engine | Open-source Zero-DRS `NvPresent64.dll` Unlocker | Hardware NVOF API 5 + QUA2 Fix 31–38 |
| Graphics APIs | DirectX 11, DirectX 12, Vulkan | DirectX 11, DirectX 12, Vulkan |
| Stores & Emulators | Steam, MS Store, EGS, GOG, DuckStation, PCSX2 | Steam, MS Store, EGS, GOG, DuckStation, PCSX2 |
| HDR Support | Native via Driver Smooth Motion | HDR FP16 (`R16G16B16A16_FLOAT`) + SDR |
| NVPI Required | No (safe alongside existing NVPI tweaks) | No |
| External CRT DLLs | None (statically linked `/MT`) | None (statically linked `/MT`) |
| Config & Hotkey | Optional `nvsmooth30.ini`, `SourceFpsCap`, `F11` | Optional `nvsmooth30.ini`, `SourceFpsCap`, `F11` |

### Smooth Motion Installation

1. Download and extract **`SmoothMotion-2.9.0-Fix38-Unified-RTX20-RTX30.zip`** from **[Releases](../../releases)**.
2. Run **`SmoothMotion_Manager.exe`** (it automatically selects the **RTX 30** or **RTX 20** tab for your GPU).
3. Select your game EXE or folder, review the installation plan, and click **Install**.
4. *(Optional)* Copy **`nvsmooth30.ini.example`** beside the game EXE as **`nvsmooth30.ini`** to set `SourceFpsCap`, change `ToggleKey` (default `F11`), or adjust Vulkan/HDR options.
5. **Upgrading from Fix 4 / Fix 5 / Fix 37**: Simply run **Install** on the game again to upgrade cleanly in place. If you previously enabled Smooth Motion in NVIDIA Profile Inspector only as a workaround for older builds, you can safely reset that flag back to default.
6. **Uninstalling**: Use the Manager or double-click **`uninstall.bat`** beside the game EXE.

---

## DLSSG / Multi-Frame Generation (MFG) Install

### RTX 3000 Series

1. Fully exit the game and back up any existing mod proxy DLL and INI outside the game folder.
2. Copy the DLSSG package's `version.dll` and `dlssg_sm86.ini` beside the game's actual rendering EXE.
   - If `version.dll` is already used by another mod, choose **one** alternative DLL name from the `altnative` folder that the game loads.
   - Preserve any other mods and keep the game's original DLSSG files intact.
3. Launch the game, enable **Frame Generation** in graphics settings, and select up to **X6** if supported.

### RTX 2000 Series

Follow the exact same installation steps as the **RTX 3000 Series** section above.

---

## Building Smooth Motion From Source

Full C++ source code (including `source/rtx30/rtx30_runtime.cpp`, the RTX 20 Turing engine, Manager, Installer, and Diagnostics) is included in the release archive. With Visual Studio 2022 Build Tools installed, run:

```bat
source\build_msvc.bat

Credits

• sdii1995 — DLSSG / MFG work.
• ThirteenAG and contributors — Ultimate ASI Loader.
