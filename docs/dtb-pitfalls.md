# DTB Alignment & Bring-Up Pitfalls (`merlinx` / MT6768)

MediaTek MT6768 Little Kernel (LK) has strict requirements on the Android `boot.img` v2 DTB section. Several subtle DTB mistakes produce **silent 10–11 second watchdog reboots** (stuck on the OEM + Android logo with zero UEFI output) or an immediate **`error cmdline overflow`** panic in LK.

This document records every verified DTB pitfall and the exact recipe used to generate the clean `Resources/DTBs/merlinx.dtb`.

## Pitfall 1: Never Use a Runtime-Dumped `/sys/firmware/fdt` as `boot.img` DTB

Earlier commits stored a **252,320-byte** `merlinx.dtb` dumped from `/sys/firmware/fdt` of a running Android system. That dump breaks MediaTek LK in two ways:

1. **`error cmdline overflow` -> immediate reboot**:
   A runtime `/sys/firmware/fdt` dump already has LK's previously injected `/chosen/bootargs` baked into it (~**1,240 bytes** of `androidboot.*`, `ramoops.*`, `LCM_name=...`, etc.). At boot, LK reads `/chosen/bootargs` from the `boot.img` DTB and appends `boot.img`'s `--cmdline` plus another ~1,000 bytes of dynamic `androidboot.*` flags, overflowing LK's fixed cmdline buffer.
2. **Silent 10–11s WDT reboot even after deleting `/chosen/bootargs`**:
   Even with `/chosen/bootargs` stripped via `fdtput -d`, a runtime-dumped DTB is ~250 KB (over 2× larger than a compile-time MT6768 base DTB) and still contains ~39 stale runtime `/chosen` properties (`atag,mem`, `atag,videolfb`, `linux,initrd-start/end`, `mrdump,*`) plus pre-merged DTBO nodes. MediaTek LK fails handoff or trips the MT6768 watchdog at 10–11 seconds before UEFI displays anything.

## Pitfall 2: `merlin.dts` Is a DTBO Overlay — Compile `mt6768.dts` as the Base DTB

In Xiaomi's MT6768 Android S kernel ([`Dracen-W/android_kernel_xiaomi_mt6768_S`](https://github.com/Dracen-W/android_kernel_xiaomi_mt6768_S)):

- `arch/arm64/boot/dts/mediatek/merlin.dts` is the **board DTBO overlay** (it has no root `compatible`, `model`, or `/chosen` node).
- `arch/arm64/boot/dts/mediatek/mt6768.dts` is the **clean compile-time base DTB** (`compatible = "mediatek,MT6768"`, `model = "MT6768"`, clean 188-byte `/chosen/bootargs`).

At boot, MediaTek LK loads the base DTB from `boot.img` and overlays the stock `dtbo` partition onto it using `/__symbols__`.

### How `Resources/DTBs/merlinx.dtb` Was Built

Always pass **`-`** **`@` (`dtc -@`)** so `/__symbols__` is emitted for LK DTBO overlay resolution:

```bash
# Sparse-checkout DTS + dt-bindings from Dracen-W/android_kernel_xiaomi_mt6768_S
mkdir -p /tmp/stub_inc/generated
touch /tmp/stub_inc/generated/autoconf.h

cpp -nostdinc \
  -I /tmp/stub_inc \
  -I "$KSRC/include" \
  -I "$KSRC/arch/arm64/boot/dts" \
  -I "$KSRC/arch/arm64/boot/dts/mediatek" \
  -undef -x assembler-with-cpp \
  "$KSRC/arch/arm64/boot/dts/mediatek/mt6768.dts" \
  /tmp/mt6768.dts.pre

dtc -@ -I dts -O dtb \
  -Wno-unit_address_vs_reg -Wno-unit_address_format -Wno-simple_bus_reg \
  -o Resources/DTBs/merlinx.dtb /tmp/mt6768.dts.pre
```

Expected properties of a valid clean DTB:
- **Size**: `~104 KB` (`104,169` bytes for `mt6768_S` with `-@`; compare with sibling `lancelot.dtb` at `109,228` bytes).
- **`/`**: `compatible = "mediatek,MT6768"`, `model = "MT6768"`.
- **`/chosen`**: Only `bootargs` (~188 bytes, no `androidboot.*`), `kaslr-seed`, `phandle`.
- **`/__symbols__`**: Present (`chosen`, `cpu0`, `cluster0_opp`, ...).

## Pitfall 3: Never Repack `boot.img` with `tail=0` (Missing DTB Bytes)

If you manually repack `boot.img` by reusing an old header that has `dtb_size > 0` without appending the actual DTB bytes at EOF (`dtb_file_off = pagesize + align(ksz) + align(rsz)`):

- It may accidentally boot **only** if `ksz` and `rsz` stay identical to an older image that previously wrote a valid DTB at that exact flash offset.
- The moment `ksz` or `rsz` changes by even 1 page (2048 bytes), `dtb_file_off` shifts onto stale ramdisk zeros or misaligned flash bytes, causing LK to hang for 10–11s until WDT reset.

**Rule**: Always pack `boot.img` with `Resources/Scripts/mkbootimg.py --dtb Resources/DTBs/merlinx.dtb` so `dtb_size` and the trailing DTB payload are always consistent.

## Pitfall 4: FDT Load Window Ceiling in `MerlinxBootMemoryDxe`

In `Resources/Configs/merlinx.toml`, LK loads the DTB at:

```text
dtb_addr = base + dtb_offset = 0x40078000 + 0x0BC08000 = 0x4BC80000
```

In `Platforms/Xiaomi/merlinxPkg/Drivers/MerlinxBootMemoryDxe/MerlinxBootMemoryDxe.c`, the next available RAM region (`low-after-fdt`) starts at **`0x4BCBE000`**, leaving **`0x3E000` (`253,952` bytes)** for the FDT before overlapping `low-after-fdt`. A ~104 KB clean compile-time DTB fits comfortably with ~150 KB of headroom for LK's runtime `/chosen` expansion and DTBO merge.
