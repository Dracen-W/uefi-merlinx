# Physical Memory Map (`merlinx` / MT6768)

`merlinx` ships with 4 GiB LPDDR4X spanning `0x40000000..0x13FFFFFFF`. MediaTek preloader, ATF, TEE, Modem (MD), SCP, and the pre-initialized DSI framebuffer carve fixed reserved regions out of this space.

Memory registration is split across two stages in `merlinxPkg`:

1. **`Library/MemoryMapLib/MemoryMapLib.c` (SEC / PrePi)**: Maps the UEFI stack, 3 MiB FD, 60 MiB DXE heap, all hardware-reserved DDR holes (`MEM_RES`), and SoC MMIO registers (`MMAP_IO`) before the MMU is enabled.
2. **`Drivers/MerlinxBootMemoryDxe/MerlinxBootMemoryDxe.c` (DXE)**: Reads the FDT address passed by LK in `x0`, reserves the FDT and initrd ranges in the GCD, publishes the FAT32 initrd as an `EFI_BLOCK_IO_PROTOCOL` volume for `UniXNU` / `DarwinBoot`, and adds the remaining free RAM chunks (`mAvailableMemory[]`) into the UEFI memory map.

## Boot-Time & Reserved DDR Regions (`MemoryMapLib.c`)

| Region | Physical Base | Size | Type | Notes |
| :--- | :--- | :--- | :--- | :--- |
| UEFI Stack | `0x40000000` | `256 KiB` | `BsData` | Early SEC/PrePi stack |
| UEFI FD | `0x40080000` | `3 MiB` | `BsData` | `SILICIUM_UEFI.fd` (`FD_BASE`) |
| DXE Heap | `0x40380000` | `60 MiB` | `Conv` | Primary UEFI allocator pool |
| Initrd (Ramdisk) | `0x47C80000` | `≤ 62 MiB` | `Reserved` (DXE) | Loaded by LK (`base + 0x07C08000`), published as BlockIO |
| FDT (DTB) | `0x4BC80000` | `≤ 248 KiB` | `Reserved` (DXE) | Loaded by LK (`base + 0x0BC08000`), `low-after-fdt` starts at `0x4BCBE000` |
| ATF Reserved | `0x4CE00000` | `384 KiB` | `Reserv` | ARM Trusted Firmware |
| AEE / Pstore / Minidump | `0x4D000000` | `1 MiB` | `Reserv` | MediaTek crash/pstore buffers |
| AP MD NC SMEM | `0x6C000000` | `9 MiB` | `Reserv` | Modem non-cached shared memory |
| TEE Reserved | `0x70000000` | `112 MiB` | `Reserv` | TrustZone / TEE |
| SPM Reserved | `0x77FF0000` | `64 KiB` | `Reserv` | System Power Manager |
| AP MD C SMEM | `0x7A000000` | `12 MiB` | `Reserv` | Modem cached shared memory |
| Framebuffer (`OVL0`) | `0x7CDB0000` | `34.75 MiB` | `Reserv` (`WT`) | Pre-initialized LK display scanout (`0x7D6B0020` / `0x7D784000`) |
| TEE REE / SecMem / SSPM / Log | `0x7F000000` | `16 MiB` | `Reserv` | Secure & SSPM carveouts |
| SCP Reserved | `0x9F900000` | `6 MiB` | `Reserv` | System Companion Processor |
| CCCI Tag Mem | `0x9FFF0000` | `64 KiB` | `Reserv` | Modem CCCI metadata |
| **MD Mem Usage** | `0xAE000000` | **`256 MiB`** | `Reserv` | Modem DRAM carveout (largest mid-RAM hole) |
| TEE Log / ATF Log / Ramdump | `0xBFC00000`..`0xBFFF0000` | `896 KiB` | `Reserv` | Scattered high-32-bit secure logs |

## XNU 3 GiB Excluded-Range Window (`DarwinBoot@59fcf5d`)

With `UniXNU-merlinx` `owned_memory_size = 0xC0000000` (3072 MiB) and `owned_memory_excluded_ranges = 64`, `DarwinBoot@59fcf5d` selects the upper 3 GiB window (`0x80000000..0x140000000`) and passes the 7 reserved holes inside that span to XNU via `darwinboot-memory-excluded`:

- `0x9F900000..0x9FF00000` (6,144 KB)
- `0x9FFF0000..0xA0000000` (64 KB)
- `0xAE000000..0xBE000000` (262,144 KB)
- `0xBFC00000..0xBFC20000` (128 KB)
- `0xBFE00000..0xBFE40000` (256 KB)
- `0xBFF70000..0xBFFF0000` (512 KB)
- `0x140000000..0x1401C8000` (1,824 KB)

Verified on iOS 16.7.16 (`20H392`): `pmap_startup()` registers **752,461** page entries (`67,768` excluded = `264.7 MiB`, `0` unused), giving `vm_page_bootstrap` **684,693 free + 33,971 wired = 718,664 pages (`2,807.3 MiB` / ~2.74 GiB usable RAM)**.
