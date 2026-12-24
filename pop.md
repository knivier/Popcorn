# Popcorn shell modules

A pop is a kernel module that displays information or runs an interactive tool
such as Dolphin. Pops use the same console as the shell. Drivers own the hardware
state, and the FAT32 implementation lives in [fs](src/rust/popcorn_kernel/src/fs/).

## How registration works

During [startup](src/core/init.c), C calls
[`rust_pops_register()`](src/rust/popcorn_kernel/src/pops/mod.rs).
The [Rust registry](src/rust/popcorn_kernel/src/pops/registry.rs) passes
each module’s address to [`register_pop_module()`](src/core/pop_module.c).

The C table stores pointers without copying the modules. It holds ten entries
and silently skips further registrations. A module and its two C strings must
remain valid for the lifetime of the kernel.

The [C header](src/includes/pop_module.h) and [Rust ABI](src/rust/popcorn_kernel/src/abi.rs)
describe the same layout.

```c
typedef struct {
    const char* name;
    const char* message;
    void (*pop_function)(unsigned int start_pos);
} PopModule;
```

`execute_all_pops()` calls the registered callbacks in order, advancing the
starting position by one console row per callback. The shell dispatches named
commands separately in [shell.c](src/core/shell.c).

## Adding a Rust pop

Start with [uptime.rs](src/rust/popcorn_kernel/src/pops/uptime.rs).
Its callback reads the timer, formats the tick count into a fixed buffer and
restores the cursor after printing.

1. Add a file in [pops](src/rust/popcorn_kernel/src/pops/) and declare it in `mod.rs`.
2. Define a static `PopModule` with NUL-terminated strings and an
   `extern "C" fn(u32)` callback. Use `CursorGuard::save()` before changing
   the cursor and call `restore()` on every return path.
3. In `registry.rs`, pass the module’s address to `register_pop_module()`
   alongside the other registrations.
4. For a shell command, add the name, help text and handler in `shell.c`.
5. Rebuild with `./scripts/core.sh all` and boot with `./scripts/core.sh run-uefi`.
   Run the command twice, then type `help` to check the cursor and text colors.
