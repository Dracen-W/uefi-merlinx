# Patches & `MuPatches` Policy

## Mandatory Patch: `patches/0001-merlinx-custom-boot-menu.patch`

Applied to `Mu_Basecore` during every `merlinx` firmware build (configured in `UniXNU-merlinx/board.toml` under `[firmware] patches`). Without this patch, `merlinx` will **not** display UEFI output and will **watchdog-reboot in 10–11 seconds**:

1. **`MdeModulePkg/Application/BootManagerMenuApp/BootManagerMenu.c`**:
   - Skips `EfiBootManagerConnectAll()` (`BootManagerMenu: skip ConnectAll (eMMC timeout workaround)`). Calling `ConnectAll` probes the eMMC controller in a path that hangs on MT6768 until the hardware watchdog fires at ~10–11s.
   - Replaces Unicode box-drawing glyphs with ASCII lookalikes (`+`, `-`, `|`) and provides a custom GOP boot menu (`BootManagerMenuFont.h`).
2. **`MdeModulePkg/Library/FrameBufferBltLib/FrameBufferBltLib.c`**:
   - Preserves opaque alpha (`0xFF`) during framebuffer blts. MediaTek OVL0 blends layers using the framebuffer alpha channel; without opaque alpha, UEFI writes invisible pixels (`alpha=0x00`) and the screen stays stuck showing only the underlying OEM + Android boot logo.

## Reference-Only: `Resources/MuPatches/`

`Resources/MuPatches/` (`AsmMacroLib.patch`, `Auth-Service.patch`, `Boot-Manager.patch`, `Gic-Spurious.patch`, `Timer.patch`, `Usb-Bus.patch`) is retained from upstream `Project-Silicium/Mu-Silicium` **for reference only**.

- Do **not** blindly apply `Resources/MuPatches/*.patch` to `Mu_Basecore` for `merlinx` builds.
- `Boot-Manager.patch` conflicts with `patches/0001-merlinx-custom-boot-menu.patch`, and the remaining patches are not required on MT6768 with the pinned `Mu_Basecore` submodule.
