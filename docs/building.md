# Building `uefi-merlinx`

`uefi-merlinx` builds `SILICIUM_UEFI.fd` (3 MiB, `0x300000` bytes) using EDK II `CLANGPDB` targeting `AARCH64`, and packages it into an Android `boot.img` v2 image via `BootShim` + `Resources/Scripts/mkbootimg.py`.

## Prerequisites (Linux x86_64)

macOS host builds are **not** supported by EDK II `CLANGPDB` / `BaseTools` without a Linux container or VM. On Debian/Ubuntu Linux:

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential uuid-dev nasm acpica-tools \
  device-tree-compiler python3 git \
  clang-19 lld-19 llvm-19
```

> **Path constraint**: Do **not** place the workspace in a path containing `=` characters (for example `foo=bar/`). EDK II's generated `GNUmakefile` passes raw paths into Make variable rules and fails with `recipe commences before first target`. Use a clean path such as `/tmp/uefi-build` or `~/work/uefi-merlinx`.

## 1. Initialize Submodules

```bash
git submodule update --init --depth 1 -- \
  Common/Mu \
  Common/Mu_OEM_Sample \
  Mu_Basecore \
  Silicon/Silicium/OpensslPkg/Library/OpensslLib/openssl

git -C Mu_Basecore submodule update --init --depth 1
```

## 2. Build EDK II `BaseTools`

```bash
make -C Mu_Basecore/BaseTools/Source/C -j$(nproc)
```

## 3. Apply the Mandatory `merlinx` Patch

Before running `build`, apply `patches/0001-merlinx-custom-boot-menu.patch` to `Mu_Basecore` (see [docs/patches.md](patches.md) for why this is required):

```bash
git -C Mu_Basecore apply --check ../patches/0001-merlinx-custom-boot-menu.patch
git -C Mu_Basecore apply ../patches/0001-merlinx-custom-boot-menu.patch
```

> Revert it after building (`git -C Mu_Basecore apply --reverse ../patches/0001-merlinx-custom-boot-menu.patch`) if you want to keep the `Mu_Basecore` submodule clean. `UniXNU-merlinx`'s `scripts/unixnu/firmware.py` applies and reverts this automatically.

## 4. Build `SILICIUM_UEFI.fd`

Prepare `edk2-conf/` (`target.txt`, `tools_def.txt`, `build_rule.txt` copied from `Mu_Basecore/BaseTools/Conf/*.template`) and symlink `clang-19` / `lld-link-19` / `llvm-lib-19` as `clang` / `lld-link` / `llvm-lib` in a `llvm-bin/` directory, then run:

```bash
export PYTHON_COMMAND=python3
export WORKSPACE=/path/to/uefi-merlinx
export EDK_TOOLS_PATH=$WORKSPACE/Mu_Basecore/BaseTools
export CONF_PATH=/path/to/edk2-conf
export CLANGPDB_BIN=/path/to/llvm-bin/
export PACKAGES_PATH="$WORKSPACE:$WORKSPACE/Platforms/Xiaomi:$WORKSPACE/Silicon/MediaTek:$WORKSPACE/Silicon/Silicium:/path/to/UniXNU-merlinx/package:/path/to/UniXNU-merlinx/drivers/DarwinBoot:$WORKSPACE/Mu_Basecore:$WORKSPACE/Common/Mu:$WORKSPACE/Common/Mu_OEM_Sample"
export PATH="$CLANGPDB_BIN:$EDK_TOOLS_PATH/BinWrappers/PosixLike:$EDK_TOOLS_PATH/Source/C/bin:$PATH"

cd "$WORKSPACE"
build -n $(nproc) \
  -a AARCH64 \
  -t CLANGPDB \
  -b DEBUG \
  -p Platforms/Xiaomi/merlinxPkg/merlinx.dsc \
  -D FD_BASE=0x40080000 \
  -D FD_SIZE=0x00300000 \
  -D FD_BLOCKS=0x300 \
  -D ENABLE_SECUREBOOT=0 \
  -D DEVICE_MODEL=merlinx \
  -D MEMORY_PROTECTION=TRUE \
  -D SHIP_MODE=FALSE \
  -D BUILDID_STRING=merlinx-research
```

Output firmware volume:
```text
Build/merlinxPkg/DEBUG_CLANGPDB/FV/SILICIUM_UEFI.fd   (3,145,728 bytes)
```

## 5. Package Android `boot.img` v2

1. Compile `BootShim/BootShim.S` (`FD_BASE=0x40080000`, `FD_SIZE=0x300000`, `REQUIRES_KERNEL_HEADER=1`) into a 320-byte `shim.bin`.
2. Concatenate `shim.bin + SILICIUM_UEFI.fd` and gzip-compress into `Image.gz`.
3. Pack with `Resources/Scripts/mkbootimg.py` using the exact offsets in `Resources/Configs/merlinx.toml`:

```bash
python3 Resources/Scripts/mkbootimg.py \
  --header_version 2 \
  --pagesize 2048 \
  --base 0x40078000 \
  --kernel_offset 0x00008000 \
  --ramdisk_offset 0x07C08000 \
  --second_offset 0xBFF88000 \
  --tags_offset 0x0BC08000 \
  --dtb_offset 0x0BC08000 \
  --cmdline "bootopt=64S3,32N2,64N2 androidboot.serialconsole=0" \
  --kernel Image.gz \
  --ramdisk payload-ramdisk.img \
  --dtb Resources/DTBs/merlinx.dtb \
  -o boot.img
```

Verify total size is **≤ 64 MiB (`67,108,864` bytes)** before flashing via `fastboot flash boot boot.img`.
