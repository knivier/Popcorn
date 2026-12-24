# Changelog - 0.5 Release Notes
---

## [0.5.0] — 2025-10-17 to 2026-03-10

**Release name:** 0.5  
**Baseline commit:** `7f9ceb9c7d21770b0b4407ed829f61a03191d3fa`, 2025-10-17
**Release tip (at time of writing):** `1cdcf3909055e16355edf558a5a06bc6a368b95e` — *Merge pull request #7 from knivier/finaladdits*, 2026-03-10

Popcorn 0.5 boots on x86-64 PCs from an ISO. For USB boot, use Ventoy with Secure Boot disabled. Hardware coverage is limited, so QEMU is a good place to try it first.

The kernel can switch tasks, handle timer interrupts and report CPU and memory information. The shell gained scrollback, command history and tab completion. PR #5 expanded the filesystem and Dolphin editor.

### Console and keyboard

- Major console display fixes and formatting improvements.
- Fixed keyboard interrupt handling where the handler could **double-process** input.
- Standardized console usage across pops via shared console utilities; removed unused functions and updated documentation.
- Scrollback structures, command history, and tab autocomplete foundations.
- Scrollback buffer logic fixes, cursor positioning fixes, standardized error messages, arrow-key constraints, and related command hardening in the shell-facing paths.
- README updates; removal of obsolete “trymake” references.

---

### Filesystem, Dolphin editor, and related commands

- VGA access fixes; operand bounds checking; broader error handling and validation.
- Double buffering work; `ls` / `rm` and related command behavior improvements; search/copy flows; root filesystem structures with file structs.
- Dedicated filesystem improvements branch merged: **PR #5** — *filesys_improvements*.
- Dolphin text editor: text file handling and navigation improvements; Python builder upgrades alongside Dolphin work.

---

### Boot, hardware detection, and multiboot

- Extended memory map handling and related boot-time information handling.
- CPU frequency detection, CPU detection, CPUID support, and additional hardware interaction surfaces.
- Multiboot detection attempts and fixes; multiboot information saved for later use by kernel subsystems.
- `sysinfo`-style reporting and related command surfacing.

---

### Build system, ISO, QEMU, and developer tooling

- **x64 “official conversion”**: kernel linked into an **ISO** and executed under **QEMU** as a separate step from the build.
- **Custom Python builder** oriented for Fedora-based workflows.
- Builder updated to avoid a prior ISO-centric flow and include necessary files explicitly.
- `build.sh` structure aligned with the building system used by `buildmon.py`.
- Build error cleanup commits; serial debugging cleanup; Python builder improvements to show serial output.
- Merge integration work around serial corruption recovery (`corruptundo` → `x64try` attempt) culminating in error fixes and **PR #6** merge.

---

### Kernel architecture: interrupts, memory, time, scheduling

- Interrupt-driven architecture; memory management system; timer interrupts; scheduler foundations.
- Split initialization paths to reduce monolithic startup.
- System call interface scaffolding and iterative integration.
- Successful internal restructure milestone.
- **Functioning task switch** milestone (preemption/scheduling bring-up).

---

### Syscalls and OS interfaces

- Expanded syscall surface with substantive implementations for:

  - `fork`
  - `wait`
  - `mmap` / `munmap`
  - `stat`
  - `ioctl`

- Emphasis on error handling and subsystem integration in syscall implementations.

---

### Reliability, security, and maintenance

- Refactor pass: typos, debug clutter removal, shadowing fixes, constants, utility consolidation.
- Bug fixes and security-oriented fixes (dedicated “bug and security fixes” commit).
- Stabilization “point check” commit and later build follow-ups (including `f43 build work`).
- Final integration merge: **PR #7** — *finaladdits*.

---

### Merges included in this period

| Merge | Subject |
|------|---------|
| `72d6f24` | Merge pull request **#5** from `knivier/filesys_improvements` |
| `8b6159e` | Merge pull request **#6** from `knivier/x64try` |
| `1cdcf39` | Merge pull request **#7** from `knivier/finaladdits` |

---

### Full commit appendix (chronological)

*Range:* `7f9ceb9c7d21770b0b4407ed829f61a03191d3fa..1cdcf3909055e16355edf558a5a06bc6a368b95e` (exclusive of baseline; oldest → newest)

| Commit | Date | Author | Subject |
|--------|------|--------|---------|
| `6479185` | 2025-10-17 | Knivier | Massive console display fixes |
| `f4d85dd` | 2025-10-17 | Knivier | Beautiful format, all fixed and new console output 100% working. Keyboard interrupt handler was double processing, now fixed. |
| `400f164` | 2025-10-17 | Knivier | Removed unused functions, common utils, all pops use the shared console funcs, updated all docs |
| `98824bb` | 2025-10-18 | Knivier | VGA acess fixes, bounds checking for file operands, error handling, version updates, input validation, double buffering, ls & rm commands, search, copy, rootsys w file structs |
| `a70d1ba` | 2025-10-18 | Knivier | Error handling |
| `72d6f24` | 2025-10-18 | Knivier | Merge pull request #5 from knivier/filesys_improvements |
| `40ca886` | 2025-10-18 | Knivier | x64 official conversion, Kernel is now linked into an ISO which is ran through QEMU separately. A custom build system has been created through Python for Fedora. |
| `8e9610c` | 2025-10-18 | Knivier | MD updates |
| `98f84b0` | 2025-10-19 | Knivier | Extended memmap, frequency detection, CPU detection, sysinfo commands, multiboot info saved, CPUID support added, hardware interaction |
| `30b91bb` | 2025-10-19 | Knivier | Attempted multiboot detection fixing |
| `c5838c0` | 2025-10-19 | Knivier | updated builder to not use iso system and include all files |
| `0bad2e9` | 2025-10-19 | Knivier | Added scrollback byffer structures, command history, tab autocomplete |
| `5c63e06` | 2025-10-19 | Knivier | Dolphin text editor, now handles text files |
| `d981007` | 2025-10-19 | Knivier | Dolphin navigation fixes, python builder upgrade |
| `13471ef` | 2025-10-19 | Knivier | Removed unused methods, bound checking for all commands in kernel.c, scrollback buffer logic fixed, cursor positioning fixed, standardized error messages, arrow key constraints, file size truncation wraning |
| `77d47fa` | 2025-10-19 | Knivier | trymake references removed |
| `512aaba` | 2025-10-19 | Knivier | updated readme |
| `16c490d` | 2025-10-20 | Knivier | Interrupt-driven architecture, memory management system, timer interrupts, and schedular have all been built |
| `e1da8b8` | 2025-10-20 | Knivier | separate initializement system |
| `2f10f5f` | 2025-10-20 | Knivier | System call interface |
| `a1b3641` | 2025-10-21 | Knivier | Successful restructure |
| `1751d1e` | 2025-10-21 | Knivier | Fixed the struture of build.sh to match the building system in buildmon.py |
| `dc2b8ee` | 2025-10-21 | Knivier | Rmd builderrors |
| `468fdda` | 2025-10-21 | Knivier | rmd build errors |
| `713da4b` | 2025-10-21 | Knivier | Functioning taskswitch! |
| `f0a5c9a` | 2025-10-21 | Knivier | Cleaned files and serial debugging |
| `6341a92` | 2025-10-21 | Knivier | Builder fixed to show serial output on py |
| `bb732e4` | 2025-10-21 | Knivier | Cleaned serial, fixed corruption |
| `769e440` | 2025-10-21 | Knivier | attempting merge branch 'corruptundo' into x64try |
| `636f2b8` | 2025-10-21 | Knivier | Fixed all errors |
| `8b6159e` | 2025-10-21 | Knivier | Merge pull request #6 from knivier/x64try |
| `664a4e4` | 2025-11-11 | Knivier | Refactor: fix typos, remove debug clutter, eliminate shadowing, add constants, consolidate utilities |
| `b0caad8` | 2025-11-11 | Knivier | Add advanced implementations for fork, wait, mmap, munmap, stat, and ioctl syscalls with proper error handling and subsystem integration. |
| `6db96ff` | 2025-11-14 | Knivier | bug and security fixes |
| `7c14dfb` | 2025-11-14 | Knivier | point check |
| `bbb4fda` | 2026-01-15 | Knivier | f43 build work |
| `1cdcf39` | 2026-03-10 | Knivier | Merge pull request #7 from knivier/finaladdits |
