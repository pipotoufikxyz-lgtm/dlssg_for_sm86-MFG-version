# Smooth Motion & DLSSG (MFG) for RTX 20 & RTX 30 Series

Unified repository for **Smooth Motion 3.0.0 Fix 40** (native NVIDIA Driver Neural Smooth Motion for **RTX 20 Turing** and **RTX 30+ Ampere/Ada/Blackwell**, plus NVOF Legacy fallback for **GTX 16xx**, across DirectX 11, DirectX 12, and Vulkan in a single Manager) and **DLSSG / Multi-Frame Generation (MFG)** for RTX 2000 and RTX 3000 GPUs.

**Downloads:** Check the Releases tab for the latest packages.

## Smooth Motion 3.0.0 Fix 40 — Unified RTX 20 (Turing SM 7.5) & RTX 30+

One unified Manager and runtime now runs NVIDIA's official Driver Neural Smooth Motion (`NvPresent64.dll`) natively on **both RTX 20 Series (Turing SM 7.5 Tensor Core)** and **RTX 30+ (Ampere)** GPUs — no separate managers, no NVIDIA Profile Inspector (NVPI) setup, no DRS profile writes, and no game restarts.

### What Is New in 3.0.0 Fix 40

- **Native RTX 20 Series (Turing SM 7.5) Driver Neural Port**:
  - All 20/20 non-FP8 neural optical-flow, pyramid, and frame-synthesis kernels from `NvPresent64.dll` were lifted from SM 8.9 SASS into `.version 7.8 / .target sm_75` PTX and compiled with `ptxas -arch=sm_75 -O3`, producing **9,088 native Turing `HMMA.1688` Tensor Core ops** with **0 forbidden SM 8.0+ ops**.
  - Embeds both all 20 precompiled `sm_75 -O3` cubins (zero shader-compile stutter on RTX 20) and all 20 `.target sm_75` PTX fallbacks with CRC-32 verification and automatic driver JIT fallback inside `payload/rtx30/version.dll` (`974,848 bytes`).
  - Patches `NvPresent64.dll`'s single Smooth Motion architecture gate (`3 -> 1`), intercepts `cuGetProcAddress` (v1 and v2 ABI-aware) and `cuModuleLoadData*` / `cuLibraryLoadData`, and routes RTX 20 GPUs through NVIDIA's FP16 model slot 0 across DX11, DX12, and Vulkan.
  - Pixel-verified under simulated Turing (`arch=1 / SM 7.5`) execution on Driver 621.01: 19/19 neural modules loaded (`cuModFail=0`, 65 CUDA graph executions), matching NVIDIA's native baseline at **59.01 dB PSNR** (`99.639%` within `1/255`; 17 of 19 kernels individually bit-exact `max_diff = 0`).
- **GTX 16xx Safety Guard**: Non-Tensor-Core Turing GPUs (`GTX 1650`, `GTX 1660`, `GTX 1660 Ti/Super`, TU116/TU117) are automatically detected and routed to the **NVOF Legacy** engine (`payload/native/`) instead of executing `HMMA` instructions.
- **Hallmark Manager UI Redesign (`SmoothMotion_Manager.exe`)**:
  - Redesigned with clean opaque architectural surfaces, embedded `AnthropicSans` typography (monospace reserved for paths and timestamps), **6 themes** (**Graphite**, **Paper**, **Obsidian**, **Slate**, **Warm Paper**, **Spruce**), and **5 accents** (**Cobalt**, **Indigo**, **Teal**, **Amber**, **Crimson**).
  - Replaced the old `RTX 20 | RTX 30` tabs with a recessed **NVOF Legacy | Driver Neural** engine toggle and live DXGI GPU detection (automatically selecting **Driver Neural** on RTX 20 and RTX 30+ and **NVOF Legacy** on GTX 16xx).
- **No NVPI Required / Zero DRS Edits / Zero Self-Restart**:
  - Activates `NvPresent64.dll` directly in-process without writing or deleting NVIDIA DRS profiles and without killing or relaunching the game process.
  - Works cleanly on Steam, Microsoft Store / Xbox (UWP / MSIX), Epic Games Store, GOG, standalone EXEs, DuckStation, and PCSX2, and never conflicts with existing NVIDIA Profile Inspector settings.
- **High-Resolution Frame Pacer, Vulkan Pacing & Fast Startup**:
  - Cached DriverStore `NvPresent64.dll` discovery (~31 ms warm startup) across Drivers 616.xx, 617.42, 621.01, and newer without hardcoded SHA-256 lockouts.
  - High-resolution waitable-timer pacer (`SourceFpsCap=auto` sets `floor((Hz - 2) / 2)` for tear-free VRR / G-SYNC headroom), wrapped `vkQueuePresentKHR` Vulkan pacing, Qt6 `< 320x240` helper-window filtering, 50 ms Alt-Tab self-healing watchdog, and live `F11` toggle.
- **Native ASI Plugin (`Manual/RTX30_ASI/SmoothMotion30.asi`)**: Drop-in `.asi` version of the unified Driver Neural runtime for games where `version.dll` is already occupied by OptiScaler, ReShade, or Ultimate ASI Loader.
- **Zero External CRT Dependencies**: All 6 release binaries are statically linked (`/MT`) — zero `MSVCP140.dll`, `MSVCP140_ATOMIC_WAIT.dll`, or `VCRUNTIME140.dll` crashes (`payload/rtx30/version.dll` imports only `SETUPAPI.dll`, `USER32.dll`, `ADVAPI32.dll`, and `KERNEL32.dll`).

### Feature Matrix

| Feature | RTX 30+ (Ampere / Ada / Blackwell) | RTX 20 Series (Turing SM 7.5) | GTX 16xx / NVOF Legacy |
| --- | --- | --- | --- |
| Engine | Driver Neural (`NvPresent64.dll` Zero-DRS) | Driver Neural (`NvPresent64.dll` + 20/20 Native `sm_75` Tensor Core Kernels) | Hardware NVOF API 5 + QUA2 Fix 31-38 |
| Graphics APIs | DirectX 11, DirectX 12, Vulkan | DirectX 11, DirectX 12, Vulkan | DirectX 11, DirectX 12, Vulkan |
| Stores & Emulators | Steam, MS Store, EGS, GOG, DuckStation, PCSX2 | Steam, MS Store, EGS, GOG, DuckStation, PCSX2 | Steam, MS Store, EGS, GOG, DuckStation, PCSX2 |
| HDR Support | Native via Driver Smooth Motion | Native via Driver Smooth Motion (FP16 Slot 0) | HDR FP16 (`R16G16B16A16_FLOAT`) + SDR |
| OptiScaler / ReShade ASI | Yes (`Manual/RTX30_ASI/SmoothMotion30.asi`) | Yes (`Manual/RTX30_ASI/SmoothMotion30.asi`) | Yes (`Manual/ASI_Only/new.asi`) |
| NVPI Required | No (safe alongside existing NVPI tweaks) | No (safe alongside existing NVPI tweaks) | No |
| External CRT DLLs | None (statically linked `/MT`) | None (statically linked `/MT`) | None (statically linked `/MT`) |
| Config & Hotkey | `nvsmooth30.ini`, `SourceFpsCap=auto`, `F11` | `nvsmooth30.ini`, `SourceFpsCap=auto`, `F11` | `nvsmooth30.ini`, `SourceFpsCap=auto`, `F11` |

### Smooth Motion Installation

1. Download and extract **`SmoothMotion-3.0.0-Fix40-Unified-RTX20-RTX30.zip`** from Releases.
2. Run **`SmoothMotion_Manager.exe`** (it automatically selects **Driver Neural** on RTX 20 and RTX 30+ GPUs, or **NVOF Legacy** on GTX 16xx GPUs).
3. Select your game EXE or folder, review the installation plan, and click **Install**.
4. Optional: Copy `nvsmooth30.ini.example` beside the game EXE as `nvsmooth30.ini` to configure `SourceFpsCap=auto`, `ToggleKey=F11`, `Logging=1`, or advanced Turing overrides (`ForceTuringPtx=1`).
5. **OptiScaler / ReShade users**: If `version.dll` is already used by another mod, install `Manual/RTX30_ASI/SmoothMotion30.asi` via your ASI loader instead of `version.dll`.
6. **Upgrading from Fix 4 / Fix 5 / Fix 37 / Fix 38 / Fix 39**: Simply run **Install** on the game again to upgrade cleanly in place. If you previously enabled Smooth Motion in NVIDIA Profile Inspector only as a workaround for older builds, you can safely reset that flag back to default.
7. **Uninstalling**: Use the Manager or double-click **`uninstall.bat`** beside the game EXE.

## DLSSG / Multi-Frame Generation (MFG) Install

### RTX 3000 Series
1. Fully exit the game and back up any existing mod proxy DLL and INI outside the game folder.
2. Copy the DLSSG package's `version.dll` and `dlssg_sm86.ini` beside the game's actual rendering EXE.
3. If `version.dll` is already used by another mod, choose one alternative DLL name from the `altnative` folder that the game loads.
4. Preserve any other mods and keep the game's original DLSSG files intact.
5. Launch the game, enable Frame Generation in graphics settings, and select up to X6 if supported.

### RTX 2000 Series
Follow the exact same installation steps as the RTX 3000 Series section above.

## Building Smooth Motion From Source

Full C++ source code (including `source/rtx30/rtx30_runtime.cpp`, the embedded 20/20 Turing `sm_75` kernel bundle in `source/rtx30/turing_sm75_bundle.hpp`, the NVOF Legacy engine, Manager, Installer, and Diagnostics) is included in the release archive. With Visual Studio 2022 Build Tools installed, run:

```bat
source\build_msvc.bat
