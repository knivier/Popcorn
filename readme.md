# Popcorn

I started Popcorn to learn how a computer gets from power-on to a shell prompt.
This repository contains the public 0.7 kernel for x86-64. It boots through
UEFI or GRUB Multiboot2. C and assembly handle startup, interrupts and the shell.
Rust handles device drivers, FAT32 and the shell modules I call [pops](pop.md).

I’m continuing the kernel and operating system privately as [AvalonOS](https://knivier.com/avalonos.html).

## Boot in QEMU

Install the [build dependencies](#build-dependencies), then run these commands
from the repository root.

```bash
./scripts/core.sh all
./scripts/core.sh run-uefi
```

The first command builds the kernel and UEFI loader and packages them in
`target/popcorn-uefi.img`. The second boots that image in QEMU.

At the Popcorn prompt, try `sysinfo` to see the hardware QEMU exposes, then
`mem -map` to inspect the memory layout. Run `help` for the command list.
To try the Dolphin editor, run `dol -new test.txt` and use `ls` after saving.

Run `./scripts/core.sh test-uefi` for the boot tests. The `clean` command
removes the build outputs under `target/`.

**USB boot:** Only flash `target/popcorn-uefi.img`. The images in
`target/UNSAFE/` are for QEMU only and can install automatically.
See the [UEFI loader notes](src/uefi/README.md) before using physical hardware.

## Build dependencies

Install [rustup](https://rustup.rs/) and the packages for your host below.
The [Rust toolchain file](src/rust/rust-toolchain.toml) selects nightly and
`rust-src`. The build script checks for the `x86_64-unknown-none` target.

**Fedora/RHEL:**
```bash
sudo dnf install nasm clang lld qemu-system-x86 grub2-tools-extra grub2-pc-modules xorriso mtools edk2-ovmf dosfstools
```

**Ubuntu/Debian:**
```bash
sudo apt install nasm clang lld qemu-system-x86 grub-pc-bin grub-common xorriso mtools ovmf dosfstools
```

**macOS (Homebrew):**
```bash
brew install nasm qemu xorriso mtools llvm i686-elf-grub x86_64-elf-grub x86_64-elf-binutils x86_64-elf-gcc
```

### Windows

Use WSL2 with the Linux dependencies above. From PowerShell, run the
following commands or start the graphical builder with `python scripts/gui-win.py`.

```powershell
powershell -File scripts/win.ps1 all
powershell -File scripts/win.ps1 run-uefi
```

Keep QEMU attached to image files under `target/`. Never attach a Windows
physical drive or run `test-install` from Windows.

## Other build tools

Run a platform script without arguments to open its menu.

| Script | Platform |
|--------|----------|
| `scripts/macos.sh` | macOS |
| `scripts/fedora.sh` | Fedora / RHEL |
| `scripts/linux.sh` | Generic Linux (Debian/Ubuntu/Arch/…) |

### GUI builders

| Script | Platform |
|--------|----------|
| `python3 scripts/gui-macos.py` | macOS (pywebview) |
| `python3 scripts/gui-fedora.py` | Fedora (Tkinter) |
| `python3 scripts/gui-linux.py` | Linux (Tkinter) |
| `python scripts/gui-win.py` | Windows via WSL2 (Tkinter) |

## Reading the kernel

- [Startup](src/core/init.c) sets up the kernel and registers the pops.
- [Shell](src/core/shell.c) parses commands and calls their handlers.
- [Rust kernel crate](src/rust/popcorn_kernel/src/) contains the drivers, filesystem and pops.
- [Build scripts](scripts/lib/) compile the kernel and prepare the boot images.
- [Development history](roadmap.md) tracks work on the public kernel.
  The [ExoCore notes](roadmap-UTD.md) describe proposed designs.
