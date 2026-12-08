# uefi-merlinx

[![Platform](https://img.shields.io/badge/SoC-MediaTek%20MT6768%20%2F%20Helio%20G85-1F6FEB)](docs/memory-map.md)
[![Target](https://img.shields.io/badge/Device-Xiaomi%20Redmi%20Note%209%20(merlinx)-2EA043)](docs/building.md)
[![Firmware](https://img.shields.io/badge/Base-Project%20Mu%20%2F%20Silicium%20UEFI-6E40C9)](docs/patches.md)

Dedicated EDK II / Project Mu UEFI firmware repository for the **Xiaomi Redmi Note 9 (`merlinx`, MediaTek MT6768 / MT6769Z / Helio G85)**, streamlined from [Project-Silicium/Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium) for [Dracen-W/UniXNU-merlinx](https://github.com/Dracen-W/UniXNU-merlinx) (iOS 16.7.16 / Darwin 22.6.0) and standalone ARM64 UEFI boot.

> **Why a standalone single-device repo?** Unrelated device packages (85 boards), unused SoC trees (`Nvidia`, `Qualcomm`, `Samsung`, `MT6789Pkg`), 161 unrelated DTBs, and 40 MB of unrelated device photos were pruned so the repository stays fast to clone, easy to audit, and free of upstream merge churn. Only `merlinx` and its MT6768 sibling reference `lancelot` (Redmi 9) are retained.

## Hardware Target (`merlinx`)

| Component | Details |
| :--- | :--- |
| **Device** | Xiaomi Redmi Note 9 (`merlin` / `merlinx`, `merlinnfc`) |
| **SoC** | MediaTek MT6768 / MT6769Z (Helio G85), ARMv8.2-A (6× Cortex-A55 + 2× Cortex-A75) |
| **RAM** | 4 GiB LPDDR4X (`0x40000000..0x13FFFFFFF`), ~2.74 GiB (`2,807.3 MiB`) usable in XNU via `DarwinBoot@59fcf5d` excluded-range window |
| **Display** | 1080×2340 DSI panel, pre-initialized by MediaTek LK (`0x7D6B0020` / OVL0 active scanout `0x7D784000`) |
| **Storage** | eMMC 5.1 (`MSDC0` at `0x11230000`) + initrd FAT32 ramdisk published via `MerlinxBootMemoryDxe` |
| **Buttons** | Volume Down via MTK Keypad matrix (`0x10010000`); Volume Up (`HOMEKEY`) & Power (`PWRKEY`) via MT6358 PMIC (`MT6358PmicDxe`) |
| **UEFI Load Address** | `FD_BASE = 0x40080000`, `FD_SIZE = 0x00300000` (3 MiB), Android `boot.img` v2 (`pagesize=2048`) |

## Documentation

- **[Building Guide](docs/building.md)** — Linux / UniXNU build steps, EDK II `BaseTools`, `CLANGPDB` toolchain, and `mkbootimg.py` v2 packaging.
- **[DTB Alignment & Bring-Up Pitfalls](docs/dtb-pitfalls.md)** — Critical lessons learned: why runtime-dumped `/sys/firmware/fdt` (250 KB) breaks MediaTek LK (`error cmdline overflow` / 10–11s WDT reboot), how to compile a clean base `merlinx.dtb` with `dtc -@` from `android_kernel_xiaomi_mt6768_S`, and the `tail=0` flash-offset trap.
- **[Physical Memory Map](docs/memory-map.md)** — Complete MT6768 DDR and MMIO layout across `MemoryMapLib.c`, `MerlinxBootMemoryDxe.c`, and XNU `pmap: excluded memory`.
- **[Patches & MuPatches Policy](docs/patches.md)** — Why `patches/0001-merlinx-custom-boot-menu.patch` is mandatory on `merlinx` (eMMC `ConnectAll` timeout workaround + alpha-preserving GOP blt) while `Resources/MuPatches/` is kept for reference only.

## Repository Layout

```text
uefi-merlinx/
├── BootShim/                       # ARM64 Linux-header shim prepended to SILICIUM_UEFI.fd
├── Common/                         # Submodules: Mu, Mu_OEM_Sample
├── Mu_Basecore/                    # Submodule: Project Mu EDK II basecore + BaseTools
├── Platforms/Xiaomi/
│   ├── merlinxPkg/                 # Primary board package (DSC/FDF, MemoryMapLib, KeypadDeviceLib, MerlinxBootMemoryDxe)
│   └── lancelotPkg/                # MT6768 sibling reference (Redmi 9)
├── Resources/
│   ├── Configs/                    # merlinx.toml (and lancelot.toml reference)
│   ├── DTBs/                       # Clean compile-time merlinx.dtb (104 KB) + lancelot.dtb (109 KB)
│   ├── MuPatches/                  # Reference-only upstream Mu-Silicium patches (not enabled by default)
│   └── Scripts/mkbootimg.py        # Android boot image v2 packer
├── Silicon/
│   ├── MediaTek/                   # MT6768Pkg + MediaTekPkg (MT6358 PMIC, WDT, MSDC, GIC)
│   └── Silicium/                   # Project Silicium core (Sec/PrePi, FrameBuffer, Keypad, OpenSSL)
├── patches/
│   └── 0001-merlinx-custom-boot-menu.patch  # Mandatory Mu_Basecore patch for merlinx
└── docs/                           # Technical guides & hardware bring-up documentation
```

## Quick Build (via UniXNU-merlinx)

From a `UniXNU-merlinx` checkout on Linux (x86_64):

```bash
git submodule update --init --recursive
./unixnu build firmware --uefi /path/to/uefi-merlinx
```

For manual EDK II `build` invocation and standalone `boot.img` repacking, see [docs/building.md](docs/building.md).

## Credits & License

Built on [Project Mu](https://microsoft.github.io/mu/) (Microsoft) and [Project-Silicium/Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium).  
All non-GPL code is licensed under **BSD-2-Clause-Patent** (see [LICENSE](LICENSE)); GPL drivers/libraries remain under GPLv2 or later.
