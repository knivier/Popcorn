# ExoCore design notes

This is a working design for Popcorn. The kernel would track ownership of
memory, CPU time and devices, check access rights and revoke them when needed.
Libraries and user services would choose allocation, filesystem and networking
policies.

Checked items were at least partly implemented when these notes were written.
Open items include untested work. An asterisk marks a proposed Popcorn name.
Each gate lists checks for the next phase.

```text
Applications
│
├── *LibPop applications
├── *PopNative applications
├── compatibility personalities
└── specialized exo applications
        │
        ▼
   *PopABI / *ExoABI
        │
        ▼
┌──────────────────────────────┐
│       *PopCore / ExoCore     │
│                              │
│ Protection                   │
│ Capabilities                 │
│ CPU scheduling mechanism     │
│ Memory ownership             │
│ IRQ/resource ownership       │
│ IPC/event primitives         │
│ Address spaces               │
│ Resource revocation          │
└──────────────┬───────────────┘
               │
               ▼
            Hardware
```

# Phase 0. Document the current kernel

## 0.1 Create one architecture document

- [ ] Create `docs/architecture.md`
- [ ] State that Popcorn is a hybrid exokernel/monolithic OS
- [ ] Define what remains permanently Ring 0
- [ ] Define what should eventually be movable to Ring 3
- [ ] Define what “monolithic compatibility layer” means
- [ ] Define what “ExoCore” means specifically for Popcorn
- [ ] Explicitly state that POSIX compatibility is optional
- [ ] Explicitly state that Linux ABI compatibility is not a design requirement
- [ ] Define the kernel's minimum trusted computing base
- [ ] Add a diagram of Ring 0 vs Ring 3 ownership

## 0.2 Pick placeholder Popcorn names

The ABI defines how Ring 3 code requests a service from Ring 0.

- [ ] `*Core` — minimal privileged ExoCore
- [ ] `*SecurePipe` — common syscall/application ABI
- [ ] `*DirectPipe` — raw low-level resource ABI
- [ ] `*UserPipe` — default userspace OS/library personality
- [ ] `*PopRealm` — protection/resource domain
- [ ] `*PopTask` — schedulable execution object
- [ ] `*PopSpace` — address-space resource
- [ ] `*PopCap` — capability handle
- [ ] `*PopGrant` — delegated capability
- [ ] `*PopEvent` — kernel event object
- [ ] `*PopPort` — IPC endpoint
- [ ] `*PopMem` — memory resource
- [ ] `*PopIRQ` — interrupt resource
- [ ] `*PopIO` — port/MMIO resource
- [ ] `*PopBlock` — block-device extent/resource
- [ ] `*PopDevice` — compatibility-layer device abstraction
- [ ] `*PopFS` — default userspace filesystem personality
- [ ] `*PopNet` — default userspace networking personality
- [ ] `*PopGraph` — graphics/windowing service
- [ ] `*PopPkg` — package/application format
- [ ] `*PopManifest` — application/resource manifest

---

# Phase 1. Repair Current Hardware Reliability

## 1.1 Real-hardware block write debugging

- [ ] Select a disposable USB/storage target
- [ ] Confirm correct physical device is selected
- [ ] Print selected device identifier
- [ ] Print block size
- [ ] Print total block count
- [ ] Print whether device is writable
- [ ] Print whether write lock is active
- [ ] Print requested LBA before every test write
- [ ] Print requested sector count
- [ ] Print buffer physical address
- [ ] Print buffer virtual address
- [ ] Print hardware command result
- [ ] Print controller status after completion
- [ ] Print timeout reason when command fails

### Raw write test

- [ ] Choose one sacrificial sector
- [ ] Read sector
- [ ] Save original bytes
- [ ] Write known pattern
- [ ] Read same sector immediately
- [ ] Compare every byte
- [ ] Flush device if supported
- [ ] Reset/reinitialize controller
- [ ] Read sector again
- [ ] Reboot machine
- [ ] Read sector again
- [ ] Restore original bytes

### Layer isolation

- [ ] Verify `ram0` write path
- [ ] Verify virtio-blk write path
- [ ] Verify QEMU NVMe write path
- [ ] Verify real NVMe write path
- [ ] Verify real USB MSC write path
- [ ] Verify FAT32 only after raw block path works
- [ ] Test FAT directory update
- [ ] Test cluster allocation
- [ ] Test file extension
- [ ] Test file overwrite
- [ ] Test file truncate
- [ ] Test file persistence after reboot

### GATE 1

- [ ] Real hardware can write one raw sector and read identical data after reboot
- [ ] FAT32 can persist one newly created file

---

# Phase 2. Correct the Interrupt Foundation

## 2.1 PIC cleanup

- [x] Change PIC master ICW3 to `0x04`
- [x] Change PIC slave ICW3 to `0x02`
- [x] Add `io_wait()` between PIC initialization commands
- [x] Preserve existing IRQ masks where appropriate
- [x] Ensure IRQ0 can be independently masked/unmasked
- [x] Ensure IRQ1 can be independently masked/unmasked
- [x] When enabling IRQ8–15, automatically unmask master IRQ2
- [x] Add helper `pic_send_eoi(irq)`
- [x] Correct slave-before-master EOI ordering
- [x] Add spurious IRQ7 detection
- [x] Add spurious IRQ15 detection
- [x] Record unexpected IRQ count

## 2.2 PIT correction

- [ ] Define exactly what one `global_timer.tick` means
- [ ] Keep that meaning identical in IRQ and polling mode
- [ ] Fix polling code so PIT decrements are not treated as timer periods
- [ ] Verify 100 Hz means approximately 100 ticks per real second
- [ ] Measure 10-second timer interval
- [ ] Compare timer result with an external clock
- [ ] Test GRUB PIT IRQ mode
- [ ] Test UEFI polling mode
- [ ] Verify both report similar uptime
- [ ] Verify sleep(1000 ms) lasts approximately one second
- [ ] Define constant version number to pull from as popcorn constant vcn
- [x] Fetch RTC data using Port 0x70 / 0x71

## 2.3 Build flags

- [ ] Verify all interruptible x86-64 kernel C code uses `-mno-red-zone`
- [ ] Verify freestanding compiler flags
- [ ] Verify stack protector policy
- [ ] Verify no userspace libc assumptions leak into kernel build
- [ ] Document required ABI flags

---

# Phase 3. Standardize Interrupt Entry

## 3.1 Define one interrupt frame

Create a standard structure such as:

```c
typedef struct {
    uint64_t r15;
    uint64_t r14;
    uint64_t r13;
    uint64_t r12;
    uint64_t r11;
    uint64_t r10;
    uint64_t r9;
    uint64_t r8;

    uint64_t rbp;
    uint64_t rdi;
    uint64_t rsi;
    uint64_t rdx;
    uint64_t rcx;
    uint64_t rbx;
    uint64_t rax;

    uint64_t vector;
    uint64_t error;

    uint64_t rip;
    uint64_t cs;
    uint64_t rflags;

    /* present when privilege changes */
    uint64_t rsp;
    uint64_t ss;
} *InterruptFrame;
```

Name suggestion:

- [ ] `*PopFrame`

## 3.2 Common ASM interrupt wrapper

- [ ] Save all GPRs in one consistent order
- [ ] Normalize exception error-code layout
- [ ] Push fake error code for exceptions without CPU error code
- [ ] Push vector number
- [ ] Execute `cld`
- [ ] Align stack correctly before C calls
- [ ] Pass `*PopFrame*` to C
- [ ] Restore original stack exactly
- [ ] Restore GPRs
- [ ] Remove normalized vector/error fields
- [ ] Finish with `iretq`
- [ ] Verify no C code sees a malformed stack

## 3.3 Exceptions

Add dedicated handlers for:

- [ ] \#DE divide error
- [ ] \#DB debug
- [ ] \#BP breakpoint
- [ ] \#OF overflow
- [ ] \#BR bound-range
- [ ] \#UD invalid opcode
- [ ] \#NM device unavailable
- [ ] \#DF double fault
- [ ] \#TS invalid TSS
- [ ] \#NP segment not present
- [ ] \#SS stack fault
- [ ] \#GP general protection
- [ ] \#PF page fault
- [ ] \#MF x87 FP
- [ ] \#AC alignment check
- [ ] \#MC machine check
- [ ] \#XM SIMD FP

## 3.4 Fault reporting

- [ ] Print vector
- [ ] Print error code
- [ ] Print RIP
- [ ] Print RSP
- [ ] Print CS
- [ ] Print SS where available
- [ ] Print RFLAGS
- [ ] Print CR2 for #PF
- [ ] Decode #PF bits
- [ ] Print CR3
- [ ] Print current `*PopTask`
- [ ] Print current `*PopRealm`
- [ ] Dump a few stack words
- [ ] Halt only for fatal Ring-0 faults

### GATE 2

- [ ] Exception self-tests work
- [ ] Timer IRQ runs continuously
- [ ] Keyboard IRQ runs continuously
- [ ] No random crashes from ABI stack alignment

---

# Phase 4. Rebuild Context Switching Properly

## 4.1 Separate concepts

Stop treating all of these as one object:

- [ ] Define `*PopTask` = CPU execution context
- [ ] Define `*PopRealm` = protection/resource ownership domain
- [ ] Define `*PopSpace` = address space
- [ ] Allow one `*PopRealm` to eventually own multiple `*PopTask`s
- [ ] Allow multiple tasks to share one address space later

## 4.2 Switch using interrupt frames

- [ ] Timer interrupt receives `*PopFrame`
- [ ] Save interrupted frame into current task
- [ ] Scheduler chooses next task
- [ ] Load selected task's frame
- [ ] Restore CR3 when address space differs
- [ ] Return through `iretq`
- [ ] Remove timer-preemption dependency on normal C `context_save()`
- [ ] Keep cooperative yield behavior compatible

## 4.3 Cooperative scheduling

- [ ] Implement `yield`
- [ ] Make `yield` enter same scheduler mechanism
- [ ] Verify yielding task resumes exactly after yield
- [ ] Verify callee-saved registers survive
- [ ] Verify caller-saved registers behave according to ABI
- [ ] Verify stack pointer survives

## 4.4 Kernel task trampoline

- [ ] `*PopTaskEntry`

Flow:

```text
iretq/context restore
       ↓
*PopTaskEntry
       ↓
task_function(argument)
       ↓
*PopTaskExit
```

Tasks:

- [ ] Ensure C entry stack obeys SysV ABI
- [ ] Provide task argument
- [ ] Catch normal task return
- [ ] Mark returned task dead
- [ ] Reschedule
- [ ] Never fall off stack into garbage

## 4.5 Scheduler stress tests

- [ ] Create task A counter
- [ ] Create task B counter
- [ ] Create task C counter
- [ ] Preempt all three at 100 Hz
- [ ] Run 1 minute
- [ ] Run 10 minutes
- [ ] Run 1 hour
- [ ] Verify all counters progress
- [ ] Verify no register corruption
- [ ] Verify no stack corruption
- [ ] Verify keyboard remains responsive
- [ ] Verify filesystem still works
- [ ] Verify sleep/wake works

### GATE 3

- [ ] Millions of context switches without corruption

---

# Phase 5. Clean the GDT/TSS Design

## 5.1 Standard selector map

Eliminate magic numbers.

Proposed layout:

```text
0x00  null
0x08  kernel code
0x10  kernel data
0x18  user data
0x20  user code
0x28  TSS low
0x30  TSS high
```

- [ ] Define selectors in one header
- [ ] Replace literal `0x08`
- [ ] Replace literal `0x10`
- [ ] Define user selectors with RPL3
- [ ] Define DPL3 user code descriptor
- [ ] Define DPL3 user data descriptor
- [ ] Reload segment registers appropriately
- [ ] Verify CS after GDT initialization
- [ ] Verify TR after `ltr`

## 5.2 TSS

- [ ] Create one clearly typed x86-64 TSS struct
- [ ] Stop manually writing magic byte offsets where possible
- [ ] Set `rsp0`
- [ ] Keep dedicated #DF IST
- [ ] Keep dedicated critical-fault IST
- [ ] Add guard pages to IST stacks later
- [ ] Document IST numbering
- [ ] Verify `ltr` succeeds
- [ ] Verify TSS descriptor layout

---

# Phase 6. Build the Ring-3 Memory Boundary

## 6.1 User mappings

- [ ] Add `vmm_map_user_4k()`
- [ ] Add `vmm_unmap_user_4k()`
- [ ] Add `vmm_map_user_range()`
- [ ] Add read-only user mapping support
- [ ] Add writable user mapping support
- [ ] Add NX user mapping support
- [ ] Ensure U/S bit propagates through PML4
- [ ] Ensure U/S bit propagates through PDPT
- [ ] Ensure U/S bit propagates through PD
- [ ] Ensure U/S bit propagates through PT
- [ ] Ensure kernel mappings remain supervisor-only

Proposed custom wrapper:

- [ ] `*PopSpaceMap()`
- [ ] `*PopSpaceUnmap()`

## 6.2 Define user address layout

Example only:

```text
low/null guard

user executable region
user rodata
user data
user heap

shared runtime region

user stack
guard page

kernel half
```

- [ ] Reserve page zero
- [ ] Pick user image base
- [ ] Pick heap range
- [ ] Pick stack range
- [ ] Add stack guard page
- [ ] Pick shared-library/runtime area
- [ ] Document canonical-address assumptions

## 6.3 Separate user stack and kernel stack

For each `*PopTask`:

- [ ] user stack base
- [ ] user stack top
- [ ] kernel stack base
- [ ] kernel stack top
- [ ] stack size
- [ ] guard page metadata

During scheduling:

- [ ] update TSS `RSP0` to next task's kernel stack
- [ ] assert `RSP0` belongs to current task
- [ ] never use user RSP while executing normal kernel C

### GATE 4

- [ ] Kernel and user pages have visibly different page permissions

---

# Phase 7. First Ring-3 Program

Do **not** involve ELF yet.

## 7.1 Hard-coded test program

- [ ] Allocate one user code page
- [ ] Allocate one user stack page
- [ ] Write tiny machine-code program into user code page
- [ ] Mark code RX
- [ ] Mark stack RW + NX
- [ ] Prepare user RIP
- [ ] Prepare user RSP
- [ ] Prepare user CS
- [ ] Prepare user SS
- [ ] Prepare RFLAGS
- [ ] `iretq` into CPL3

## 7.2 Verify CPL

- [ ] Read CS in user program
- [ ] Confirm CPL = 3
- [ ] Attempt normal arithmetic
- [ ] Attempt user memory access
- [ ] Attempt privileged instruction
- [ ] Confirm privileged instruction faults

## 7.3 Protection test

- [ ] Attempt reading kernel memory
- [ ] Receive #PF
- [ ] Identify fault as user-originated
- [ ] Kill only offending `*PopTask`
- [ ] Keep kernel alive
- [ ] Keep another task running

### GATE 5 — POPCORN HAS USERSPACE

- [ ] User code executes at CPL3
- [ ] Kernel survives illegal user access

---

# Phase 8. Build the Real \*PopABI

## 8.1 Repair `int 0x80`

- [ ] Define exact syscall register convention
- [ ] Define syscall number register
- [ ] Define argument registers
- [ ] Define return register
- [ ] Define error convention
- [ ] Define preserved registers
- [ ] Define syscall stack frame
- [ ] Match ASM frame exactly to C struct
- [ ] Preserve return value in RAX
- [ ] Return to user with `iretq`

Proposed ABI:

```text
rax = syscall number
rdi = arg0
rsi = arg1
rdx = arg2
r10 = arg3
r8  = arg4
r9  = arg5

rax = result
```

- [ ] Document as `*PopABI v0`

## 8.2 Minimal Ring-3 syscall set

Initially keep tiny:

- [ ] `debug_write`
- [ ] `yield`
- [ ] `exit`
- [ ] `gettime`

Do **not** expose everything yet.

## 8.3 User pointer handling

Create:

- [ ] `copy_from_user()`
- [ ] `copy_to_user()`
- [ ] `user_range_readable()`
- [ ] `user_range_writable()`
- [ ] `user_string_copy()`
- [ ] maximum copied-string length
- [ ] overflow checking
- [ ] canonical-address validation

- [ ] `*PopCopyIn`
- [ ] `*PopCopyOut`

## 8.4 Ring-3 fault policy

- [ ] Distinguish CPL0/CPL3 faults
- [ ] Kernel fault → kernel panic
- [ ] User fault → terminate task/realm
- [ ] Record reason
- [ ] Record RIP
- [ ] Record CR2
- [ ] Report to parent/debugger later

### GATE 6

- [ ] Ring 3 → syscall → Ring 0 → Ring 3 works repeatedly
- [ ] Invalid user pointer cannot corrupt kernel

---

# Phase 9. User Process / Protection Domain Model

Use a protection domain to group resources.

- [ ] `*PopRealm`

A `*PopRealm` owns:

- [ ] one `*PopSpace`
- [ ] capability table
- [ ] one or more `*PopTask`s
- [ ] accounting state
- [ ] parent/creator relationship if desired
- [ ] exit state
- [ ] resource quota
- [ ] event endpoints

## 9.1 Lifecycle

- [ ] create realm
- [ ] destroy realm
- [ ] create task inside realm
- [ ] destroy task
- [ ] terminate realm when fatal
- [ ] clean address space
- [ ] release capabilities
- [ ] release kernel stacks
- [ ] release user stacks
- [ ] remove scheduler entries

Proposed API:

- [ ] `*realm_create`
- [ ] `*realm_destroy`
- [ ] `*task_spawn`
- [ ] `*task_exit`

## 9.2 Isolation tests

- [ ] Realm A writes its memory
- [ ] Realm B cannot read A private memory
- [ ] Realm B cannot write A private memory
- [ ] Realm A crash does not kill B
- [ ] Realm A cannot access B capabilities
- [ ] CR3 changes correctly
- [ ] TLB behavior is correct

---

# Phase 10. ELF64 Loader

## 10.1 ELF parsing

- [ ] Validate ELF magic
- [ ] Validate ELF class = 64-bit
- [ ] Validate little-endian
- [ ] Validate x86-64 machine
- [ ] Validate executable type
- [ ] Validate program-header bounds
- [ ] Iterate PT_LOAD segments
- [ ] Reject malformed offsets
- [ ] Reject integer overflow
- [ ] Reject segments outside user VA

## 10.2 Segment loading

- [ ] Map code RX
- [ ] Map rodata R
- [ ] Map data RW
- [ ] Handle BSS zero fill
- [ ] Respect alignment
- [ ] Set entry point
- [ ] Build initial stack
- [ ] Map guard page

Proposed custom loader:

- [ ] `*PopLoad`

## 10.3 Execute from FAT32

- [ ] Read ELF file through current FAT32 path
- [ ] Load executable
- [ ] Create `*PopRealm`
- [ ] Create `*PopTask`
- [ ] Enter Ring 3
- [ ] Program prints
- [ ] Program exits

### GATE 7

- [ ] Two different ELF binaries run simultaneously

---

# Phase 11. User Runtime

## 11.1 Build `*LibPop`

Implement the runtime primitives before adding libc.

- [ ] raw syscall wrappers
- [ ] `debug_write`
- [ ] `exit`
- [ ] `yield`
- [ ] `gettime`
- [ ] basic memory helpers
- [ ] string length
- [ ] memcpy
- [ ] memset

## 11.2 Define executable entry ABI

- [ ] Define initial stack layout
- [ ] Decide argument passing
- [ ] Decide environment mechanism
- [ ] Decide manifest pointer mechanism
- [ ] Define program entry symbol
- [ ] Add startup assembly
- [ ] Call application `main`
- [ ] call `exit` if main returns

- [ ] `*PopStart`
- [ ] `*PopMain`

---

# Phase 12. Introduce \*PopCaps

## 12.1 Capability identifier

```c
typedef uint64_t PopCap;
```

- [ ] Reserve invalid capability 0
- [ ] Encode handle generation
- [ ] Prevent stale handle reuse
- [ ] Define per-realm capability table

## 12.2 Capability entry

Each entry should track:

- [ ] object type
- [ ] object ID
- [ ] rights
- [ ] owner
- [ ] generation
- [ ] delegation rights
- [ ] revocation state

## 12.3 Rights

Proposed generic rights:

- [ ] READ
- [ ] WRITE
- [ ] MAP
- [ ] EXEC
- [ ] BIND
- [ ] SIGNAL
- [ ] WAIT
- [ ] DUPLICATE
- [ ] GRANT
- [ ] REVOKE
- [ ] CONFIGURE

## 12.4 First capability types

- [ ] `*CAP_MEM`
- [ ] `*CAP_SPACE`
- [ ] `*CAP_TASK`
- [ ] `*CAP_REALM`
- [ ] `*CAP_EVENT`

Later:

- [ ] `*CAP_IRQ`
- [ ] `*CAP_IOPORT`
- [ ] `*CAP_MMIO`
- [ ] `*CAP_BLOCK`
- [ ] `*CAP_DEVICE`
- [ ] `*CAP_CPU`

## 12.5 Capability enforcement

- [ ] Every exo call takes capability handles
- [ ] Validate handle exists
- [ ] Validate generation
- [ ] Validate required rights
- [ ] Validate caller owns/delegated cap
- [ ] Reject unauthorized access
- [ ] Log capability violations

### GATE 8

- [ ] A realm cannot operate on an object without a valid capability

---

# Phase 13. \*PopMem: Memory as an Exo Resource

The kernel should manage physical protection.

The userspace allocator should manage allocation policy.

## 13.1 Memory resource object

- [ ] physical frame ownership
- [ ] frame count
- [ ] permissions
- [ ] pinning state
- [ ] DMA suitability
- [ ] mapped address spaces

- [ ] `*PopMem`

## 13.2 Exo memory API

- [ ] `*exo_mem_alloc`
- [ ] `*exo_mem_release`
- [ ] `*exo_mem_map`
- [ ] `*exo_mem_unmap`
- [ ] `*exo_mem_protect`
- [ ] `*exo_mem_grant`

## 13.3 Move malloc policy out of kernel

Current conceptual direction:

```text
malloc
 ↓
*LibPop allocator
 ↓
need more pages
 ↓
*exo_mem_alloc
```

Tasks:

- [ ] implement simple userspace heap allocator
- [ ] stop normal userspace from calling kernel `malloc`
- [ ] kernel only grants pages
- [ ] LibPop manages sub-page allocations

### GATE 9

- [ ] A user process can implement its own allocator entirely above page allocation

---

# Phase 14. \*PopEvents

Start with an event counter and a wait queue.

## 14.1 Event object

- [ ] event ID
- [ ] wait queue
- [ ] pending count/state
- [ ] owning realm
- [ ] capability

- [ ] `*PopEvent`

## 14.2 API

- [ ] `*event_create`
- [ ] `*event_wait`
- [ ] `*event_signal`
- [ ] `*event_poll`
- [ ] `*event_destroy`

## 14.3 Integrate scheduler

- [ ] waiting task becomes blocked
- [ ] event signal wakes waiter
- [ ] timeout support
- [ ] multiple waiters
- [ ] event teardown wakes/errors waiters

---

# Phase 15. \*PopPorts: IPC

Use one IPC primitive for message delivery.

- [ ] `*PopPort`

## 15.1 Port mechanics

- [ ] create port
- [ ] destroy port
- [ ] send small message
- [ ] receive message
- [ ] blocking receive
- [ ] nonblocking receive
- [ ] sender identity
- [ ] queue capacity
- [ ] backpressure

## 15.2 Capability transfer

- [ ] attach capability to message
- [ ] transfer reduced rights
- [ ] duplicate capability
- [ ] deny unauthorized delegation
- [ ] revoke delegated object later

## 15.3 Shared-memory IPC

- [ ] grant memory capability
- [ ] map into second realm
- [ ] establish event pair
- [ ] build zero-copy transport

### GATE 10

- [ ] Two Ring-3 realms communicate without kernel understanding the application protocol

---

# Phase 16. \*PopGrants and Resource Delegation

## 16.1 Delegation

- [ ] parent owns object
- [ ] parent can derive reduced-right child capability
- [ ] child cannot increase rights
- [ ] capability inheritance rules defined

- [ ] `*PopGrant`

## 16.2 Revocation

- [ ] revoke one capability
- [ ] revoke child capabilities
- [ ] revoke whole delegation tree
- [ ] remove mappings on memory revoke
- [ ] wake waiters with revoked error
- [ ] safely revoke block resource
- [ ] safely revoke IRQ binding

## 16.3 Quotas

- [ ] maximum memory
- [ ] maximum tasks
- [ ] maximum capabilities
- [ ] maximum IPC ports
- [ ] CPU-time accounting
- [ ] block-resource limits

---

# Phase 17. Define the True \*ExoABI

This becomes the low-level OS interface.

## Memory

- [ ] allocate physical resource
- [ ] map memory
- [ ] unmap memory
- [ ] change permissions
- [ ] share memory

## CPU

- [ ] create task
- [ ] destroy task
- [ ] yield
- [ ] control scheduling hints
- [ ] query CPU time

## Events

- [ ] create event
- [ ] wait
- [ ] signal

## IPC

- [ ] create port
- [ ] send
- [ ] receive

## Resources

- [ ] query capability
- [ ] grant capability
- [ ] revoke capability
- [ ] inspect owned resources

## Hardware

Later:

- [ ] bind IRQ
- [ ] map MMIO
- [ ] grant I/O port
- [ ] access block extent

### GATE 11 — BASIC EXOCORE EXISTS

- [ ] Kernel primarily exposes low-level resources
- [ ] Resource ownership is capability enforced
- [ ] Higher-level policy can be implemented in Ring 3

---

# Phase 18. Turn Current Monolithic APIs into a Personality

Keep existing APIs in a compatibility layer.

- [ ] `*PopCompat`

`*PopCompat` initially provides these calls.

- [ ] open
- [ ] read
- [ ] write
- [ ] close
- [ ] ioctl
- [ ] filesystem naming
- [ ] convenience sleep
- [ ] compatibility process APIs

Initially some may still call kernel services.

Gradually move them into `*LibPop`.

Applications call `*PopCompat`, which uses `*LibPop` to reach `*ExoABI`.

---

# Phase 19. Move FD Policy into \*LibPop

## 19.1 Userspace FD table

- [ ] create userspace fd structure
- [ ] reserve 0/1/2 convention only if desired
- [ ] map fd → LibPop object
- [ ] implement close
- [ ] implement flags
- [ ] implement duplication if desired

## 19.2 Kernel stops caring about fd numbers

Target:

```text
kernel:
    knows capabilities

LibPop:
    knows fd 5
```

- [ ] migrate one test application
- [ ] preserve compatibility API
- [ ] remove kernel fd dependency from exo-native applications

---

# Phase 20. Filesystem as Policy

Reuse the FAT32 implementation.

## 20.1 Define raw block resource

- [ ] `*PopBlock`

Capability contains rights to:

- [ ] read sector range
- [ ] write sector range
- [ ] flush
- [ ] query geometry

## 20.2 First userspace filesystem

- [ ] `*PopFS`

Move gradually:

- [ ] block cache to userspace
- [ ] FAT parser
- [ ] directory traversal
- [ ] file naming
- [ ] allocation policy
- [ ] writeback policy

Kernel eventually only enforces block ownership.

## 20.3 File service option

Applications may use:

```text
app
 ↓
*PopPort
 ↓
*PopFS service
 ↓
*PopBlock
```

An alternative is to link the filesystem directly into the application.

## 20.4 VFS decision

Options for path resolution

- [ ] no global VFS
- [ ] LibPop VFS
- [ ] filesystem service namespace
- [ ] capability-based object namespace
- [ ] hybrid

Mark final choice in architecture docs.

---

# Phase 21. Modern Interrupt Platform

## ACPI

- [ ] locate RSDP
- [ ] validate checksum
- [ ] parse XSDT
- [ ] parse MADT
- [ ] enumerate CPUs
- [ ] enumerate IOAPICs
- [ ] parse interrupt source overrides
- [ ] find HPET table if present
- [ ] parse MCFG for PCIe ECAM later

## Local APIC

- [ ] detect APIC support
- [ ] enable LAPIC
- [ ] configure spurious vector
- [ ] EOI
- [ ] timer
- [ ] calibrate timer

## IOAPIC

- [ ] map IOAPIC MMIO
- [ ] read version
- [ ] program redirection entries
- [ ] route keyboard IRQ
- [ ] route timer where applicable
- [ ] disable legacy PIC during APIC mode

## MSI/MSI-X

Later:

- [ ] allocate interrupt vectors
- [ ] program MSI
- [ ] program MSI-X
- [ ] track vector ownership with `*PopIRQ`

---

# Phase 22. \*PopIRQ Resource Model

## Kernel

- [ ] represent IRQ/vector as resource
- [ ] associate ownership
- [ ] prevent two incompatible owners
- [ ] mask on owner death
- [ ] support event notification

## Userspace

- [ ] realm receives `*CAP_IRQ`
- [ ] bind IRQ → `*PopEvent`
- [ ] wait on event
- [ ] acknowledge interrupt safely
- [ ] revoke IRQ ownership

Do **not** allow arbitrary interrupt-controller programming from userspace.

---

# Phase 23. MMIO and I/O Capabilities

## \*PopIO

- [ ] represent I/O-port range
- [ ] grant read rights
- [ ] grant write rights
- [ ] restrict arbitrary port access

## MMIO

- [ ] identify PCI BAR
- [ ] create MMIO resource
- [ ] create uncached/device mapping
- [ ] map only allowed BAR into realm
- [ ] remove mapping on revocation

## Security

- [ ] prevent mapping arbitrary physical memory
- [ ] prevent mapping kernel RAM
- [ ] prevent conflicting ownership
- [ ] audit resource boundaries

---

# Phase 24. Userspace Drivers

Do this selectively.

## Start easy

Candidates:

- [ ] framebuffer
- [ ] serial after boot
- [ ] virtual/simple devices

Later:

- [ ] PS/2
- [ ] network driver
- [ ] block driver

Keep boot-critical drivers in the kernel during the initial migration.

## Driver service design

- [ ] `*PopDrive`

A driver realm receives:

- [ ] MMIO capability
- [ ] IRQ capability
- [ ] DMA capability later
- [ ] IPC port

Driver exposes protocol through `*PopPort`.

---

# Phase 25. IOMMU Before Untrusted DMA

For true hardware isolation:

## Detection

- [ ] detect Intel VT-d
- [ ] detect AMD-Vi
- [ ] parse firmware IOMMU tables

## IOMMU domains

- [ ] create DMA address space
- [ ] map owned pages only
- [ ] bind PCI device to domain
- [ ] revoke mappings
- [ ] invalidate IOTLB

- [ ] `*PopDMA`

Without this:

- [ ] mark DMA-capable userspace drivers trusted

---

# Phase 26. Networking

## 26.1 Network driver

- [ ] first QEMU virtio-net
- [ ] TX descriptors
- [ ] RX descriptors
- [ ] interrupts
- [ ] MAC address
- [ ] packet send/receive

## 26.2 Userspace network stack

- [ ] `*PopNet`

Implement:

- [ ] Ethernet
- [ ] ARP
- [ ] IPv4
- [ ] ICMP
- [ ] UDP
- [ ] DHCP

Then:

- [ ] TCP
- [ ] DNS

## 26.3 Application API

Proposed network objects

```text
*NetEndpoint
*NetFlow
*DatagramPort
```

Compatibility sockets can be a LibPop wrapper.

---

# Phase 27. Graphics

## Framebuffer ownership

- [ ] expose framebuffer capability safely
- [ ] allow graphics service to map framebuffer

Proposed compositor:

- [ ] `*PopGraph`

## \*PopGraph basics

- [ ] framebuffer initialization
- [ ] surface object
- [ ] surface creation
- [ ] surface shared memory
- [ ] basic compositing
- [ ] z-order
- [ ] cursor
- [ ] keyboard events
- [ ] mouse events
- [ ] redraw events

## Window model

Proposed window objects

- [ ] `*PopSurface`
- [ ] `*PopView`
- [ ] `*PopScene`

---

# Phase 28. Input System

## Keyboard

- [ ] convert raw scan code to event
- [ ] separate physical key from text input
- [ ] modifier state
- [ ] key repeat

## Mouse

- [ ] PS/2 mouse initially
- [ ] relative movement
- [ ] buttons
- [ ] wheel

## Future

- [ ] USB HID
- [ ] touch input

Proposed userspace protocol:

- [ ] `*PopInput`

---

# Phase 29. Time System

Replace PIT dependence.

## Clock sources

- [ ] invariant TSC
- [ ] HPET
- [ ] ACPI PM timer fallback
- [ ] PIT fallback

## Define clocks

- [ ] `*PopMonoTime`
- [ ] `*PopWallTime`

Implement:

- [ ] monotonic nanoseconds
- [ ] wall-clock time
- [ ] deadline timers
- [ ] event-based timers
- [ ] sleep without busy waiting

---

# Phase 30. SMP

Do this after single-core architecture is solid.

## CPU discovery

- [ ] MADT CPU enumeration
- [ ] BSP identification
- [ ] AP startup trampoline

## Per CPU

- [ ] GDT
- [ ] TSS
- [ ] IST stacks
- [ ] current task pointer
- [ ] runqueue
- [ ] scheduler state

- [ ] `*PopCPU`

## Synchronization

- [ ] atomic primitives
- [ ] spinlock
- [ ] IRQ-safe spinlock
- [ ] memory barriers
- [ ] per-CPU data

## Scheduler

- [ ] CPU-local queues
- [ ] task migration
- [ ] load balancing
- [ ] affinity capabilities eventually

---

# Phase 31. FPU/SIMD State

- [ ] CPUID capabilities
- [ ] enable SSE
- [ ] enable XSAVE if available
- [ ] allocate per-task extended-state area
- [ ] save on switch
- [ ] restore on switch
- [ ] test XMM preservation
- [ ] test AVX preservation if supported

---

# Phase 32. Security Hardening

## Memory

- [ ] NX kernel data
- [ ] RO kernel text
- [ ] RO user text
- [ ] guard kernel stacks
- [ ] guard user stacks
- [ ] null page unmapped
- [ ] user cannot map kernel physical pages

## CPU

- [ ] SMEP
- [ ] SMAP
- [ ] UMIP if useful
- [ ] CR0.WP
- [ ] NXE

## Syscalls

- [ ] validate all sizes
- [ ] validate arithmetic overflow
- [ ] validate every user pointer
- [ ] enforce capability rights

## Objects

- [ ] generation-count capability handles
- [ ] no stale handles
- [ ] cleanup on realm death
- [ ] revocation tests

---

# Phase 33. \*PopManifest Application Model

Store the application identity in a manifest alongside the executable.

- [ ] `*PopManifest`

Fields might include:

- [ ] app ID
- [ ] version
- [ ] entry executable
- [ ] requested memory
- [ ] requested device classes
- [ ] requested network access
- [ ] requested persistent storage
- [ ] requested capabilities
- [ ] UI permissions
- [ ] dependency list

Kernel or launcher decides which resources to grant.

---

# Phase 34. \*PopPkg Package Format

Possible package:

```text
manifest
executables
libraries
resources
signature
metadata
```

Tasks:

- [ ] package parser
- [ ] package versioning
- [ ] integrity hash
- [ ] optional signatures
- [ ] application resources
- [ ] install location
- [ ] uninstall
- [ ] dependency metadata

---

# Phase 35. Application Launcher

- [ ] `*PopLaunch`

Responsibilities:

- [ ] load package manifest
- [ ] create realm
- [ ] allocate address space
- [ ] load ELF
- [ ] create initial capability table
- [ ] grant permitted devices
- [ ] construct startup context
- [ ] launch task
- [ ] observe process exit

---

# Phase 36. Namespaces Without Unix Assumptions

Decide whether Popcorn needs a universal path tree.

Possible Popcorn resource naming:

```text
dev:kbd0
dev:display0
fs:system
fs:user
net:default
service:graph
service:audio
```

Tasks:

- [ ] design `*PopName`
- [ ] lookup resource
- [ ] bind name to capability
- [ ] user-local namespaces
- [ ] application-local namespace
- [ ] compatibility `/dev` implemented by LibPop if desired

---

# Phase 37. Service Discovery

- [ ] `*PopHub`

Provide:

- [ ] register service
- [ ] unregister service
- [ ] find service
- [ ] receive service capability
- [ ] restrict service visibility
- [ ] detect dead service

Possible services:

```text
graph
audio
net
filesystem
clipboard
package
logging
```

---

# Phase 38. Logging and Diagnostics

- [ ] `*PopLog`

## Kernel

- [ ] structured kernel log
- [ ] severity
- [ ] subsystem
- [ ] timestamp
- [ ] CPU ID
- [ ] realm ID
- [ ] task ID

## Userspace

- [ ] logging service
- [ ] app logging
- [ ] crash reports
- [ ] fault reason
- [ ] capability violation reports

---

# Phase 39. Debugger Support

- [ ] `*PopDbg`

Implement:

- [ ] enumerate realms
- [ ] enumerate tasks
- [ ] inspect registers
- [ ] inspect mappings
- [ ] inspect capabilities
- [ ] suspend task
- [ ] resume task
- [ ] single-step later
- [ ] breakpoints later

---

# Phase 40. Boot Evolution

Keep current boot paths working.

- [ ] GRUB path stays bootable
- [ ] native UEFI path stays bootable
- [ ] kernel receives normalized boot-info structure
- [ ] firmware-specific logic ends before core initialization
- [ ] boot path selects framebuffer
- [ ] boot path supplies memory map
- [ ] boot path supplies ACPI root
- [ ] boot path supplies init package/device

Proposed handoff:

- [ ] `*PopBootInfo`

---

# Phase 41. Root/System Realm

Define the capabilities of the first realm at boot.

- [ ] `*RootRealm`

It initially receives powerful capabilities:

- [ ] package/storage
- [ ] device manager
- [ ] display
- [ ] networking
- [ ] child realm creation
- [ ] resource delegation

Kernel remains more primitive.

---

# Phase 42. Resource Manager Policy

Exokernels still need resource arbitration.

But policy can live outside the kernel.

- [ ] `*PopBroker`

Possible responsibilities:

- [ ] decide memory quotas
- [ ] allocate CPU shares
- [ ] choose who gets devices
- [ ] reclaim resources
- [ ] respond to resource pressure

Kernel merely enforces decisions.

---

# Phase 43. CPU Scheduling as Exo Mechanism

Eventually split scheduler mechanism from policy.

Kernel provides:

- [ ] runnable task primitives
- [ ] CPU time accounting
- [ ] timer preemption
- [ ] safe task switch

Userspace can influence:

- [ ] priority hints
- [ ] deadline requests
- [ ] CPU affinity
- [ ] scheduling groups

Proposed API:

- [ ] `*PopSched`

Do not expose unsafe arbitrary CPU control.

---

# Phase 44. Persistent Storage Model

Rather than making the kernel understand every file:

- [ ] kernel owns raw device protection
- [ ] `*PopBlock` owns ranges
- [ ] filesystem receives ranges
- [ ] filesystem determines allocation policy
- [ ] application gets file/object capabilities

Potential future abstraction:

- [ ] `*PopObject`

Could represent durable named objects without forcing Unix inode semantics.

---

# Phase 45. Compatibility Personality

Choose which Unix interfaces the compatibility layer supports.

- [ ] `*PopCompat`

Possible compatibility features:

- [ ] argc/argv
- [ ] stdin/stdout/stderr
- [ ] fd numbers
- [ ] paths
- [ ] open/read/write
- [ ] directories
- [ ] pipes
- [ ] POSIX-ish errno
- [ ] sockets wrapper

---

# Phase 46. Native Popcorn Application API

Build something that actually differentiates Popcorn.

Potential native primitives:

- [ ] capabilities instead of global handles
- [ ] explicit shared memory
- [ ] event-driven IPC
- [ ] direct resource negotiation
- [ ] declarative manifests
- [ ] per-app resource domains
- [ ] direct device capabilities for trusted apps
- [ ] capability-safe service discovery

Proposed user-facing API:

```c
PopCap display = pop_service("graph");
PopCap surface = pop_call(display, CREATE_SURFACE, ...);
PopCap timer   = pop_event_timer(...);
```

---

# Phase 47. Native SDK

- [ ] `*PopSDK`

Include:

- [ ] C headers
- [ ] Rust crate
- [ ] linker script
- [ ] startup runtime
- [ ] package builder
- [ ] manifest builder
- [ ] emulator runner
- [ ] debugger support

Command idea:

```text
pop build
pop run
pop package
pop debug
```

Names can change.

---

# Phase 48. Rust Native API

Create safe wrappers around raw capabilities.

Possible crate:

- [ ] `*popcorn`
- [ ] `*popcorn::mem`
- [ ] `*popcorn::task`
- [ ] `*popcorn::ipc`
- [ ] `*popcorn::event`
- [ ] `*popcorn::device`
- [ ] `*popcorn::graph`
- [ ] `*popcorn::net`

Ensure unsafe resource operations remain explicitly unsafe.

---

# Phase 49. C Native API

Provide a straightforward alternative:

```c
pop_cap_t
pop_event_t
pop_port_t
pop_result_t
```

- [ ] headers
- [ ] startup library
- [ ] syscall wrappers
- [ ] capability helpers
- [ ] IPC helpers
- [ ] event helpers

---

# Phase 50. Self-hosted Shell

Move the shell into Ring 3.

- [ ] `*PopShell`

Steps:

- [ ] keep existing kernel shell for debugging
- [ ] create user-mode shell
- [ ] launch ELF programs
- [ ] list services
- [ ] inspect resources
- [ ] filesystem operations
- [ ] task/realm monitoring
- [ ] package operations

Eventually:

- [ ] kernel shell becomes emergency/debug-only

---

# Phase 51. User-Space System Monitor

- [ ] `*PopScope`

Show:

- [ ] CPU usage
- [ ] memory ownership
- [ ] realms
- [ ] tasks
- [ ] capabilities
- [ ] events
- [ ] devices
- [ ] filesystem
- [ ] network
- [ ] logs

---

# Phase 52. Audio

Eventually:

- [ ] discover audio hardware
- [ ] basic PCM output
- [ ] audio service
- [ ] shared buffers
- [ ] app streams
- [ ] mixer

- [ ] `*PopAudio`

Kernel should not need to understand “application volume.”

---

# Phase 53. Networking Service Ecosystem

Once `*PopNet` exists:

- [ ] DHCP client
- [ ] DNS resolver
- [ ] TCP service
- [ ] HTTPS/TLS library
- [ ] network permissions in manifests

Potential app model:

```text
App
 ↓
network capability
 ↓
*PopNet
```

Apps without network capability simply cannot access it.

---

# Phase 54. GUI Application Model

`*PopGraph` capabilities could grant:

- [ ] create surface
- [ ] resize surface
- [ ] submit framebuffer
- [ ] receive keyboard events
- [ ] receive pointer events

App does not receive raw framebuffer unless explicitly granted.

---

# Phase 55. Sandboxing

Capabilities make this much cleaner than Unix UID assumptions.

Profiles:

- [ ] no filesystem
- [ ] user files only
- [ ] no network
- [ ] one network endpoint
- [ ] display only
- [ ] no raw device access
- [ ] restricted CPU/memory budget

- [ ] `*PopProfile`

---

# Phase 56. Crash Isolation

- [ ] detect user fault
- [ ] terminate faulty task
- [ ] revoke capabilities
- [ ] destroy mappings
- [ ] notify parent/service
- [ ] restart service if policy says so
- [ ] preserve crash record

Kernel stays alive.

---

# Phase 57. Driver Crash Recovery

For userspace drivers:

- [ ] detect driver death
- [ ] mask IRQ
- [ ] revoke MMIO mapping
- [ ] revoke DMA mappings
- [ ] reset device if possible
- [ ] restart driver realm
- [ ] reconnect clients

---

# Phase 58. Updates / System Images

Design deliberately.

Possible model:

- [ ] read-only core system image
- [ ] writable user data
- [ ] atomic update slot
- [ ] rollback

- [ ] `*PopImage`

---

# Phase 59. Filesystem Strategy Decision

Storage options

Potential long-term options:

- [ ] FAT32 boot/interchange only
- [ ] ext2 compatibility
- [ ] custom native filesystem
- [ ] object store
- [ ] log-structured filesystem
- [ ] userspace filesystem servers

If creating native FS:

- [ ] `*PopFS2`

But do this much later than Ring 3/ExoCore.

---

# Phase 60. Custom Native Filesystem, OPTIONAL

Candidate features

- [ ] 64-bit addressing
- [ ] journaling or copy-on-write
- [ ] checksums
- [ ] allocation bitmap/tree
- [ ] directories
- [ ] timestamps
- [ ] metadata
- [ ] sparse files
- [ ] atomic rename
- [ ] crash recovery

---

# Phase 61. Virtual Memory Advanced Features

After basic userspace:

- [ ] demand-zero
- [ ] guard regions
- [ ] copy-on-write
- [ ] lazy ELF loading
- [ ] shared memory
- [ ] memory-mapped files
- [ ] page aging
- [ ] swapping only if actually desired

Proposed resource:

- [ ] `*PopVMObject`

---

# Phase 62. Memory Pressure

Kernel mechanism:

- [ ] track physical pressure
- [ ] notify interested resource manager

Userspace policy:

- [ ] choose caches to evict
- [ ] choose realms to pressure
- [ ] choose pages to discard

Proposed event:

- [ ] `*POP_EVENT_MEMORY_PRESSURE`

---

# Phase 63. CPU Resource Contracts

Possible Popcorn-native design:

```text
Realm requests:
10% CPU minimum
50 ms deadline
2 cores max
```

Kernel validates/enforces mechanism.

- [ ] `*PopCPUGrant`

Later, not required for first ExoCore.

---

# Phase 64. Capability-Based Device Assignment

Example:

```text
*RootRealm owns NVMe controller
       ↓
grants block-range capability
       ↓
*PopFS
       ↓
grants file/object capability
       ↓
Application
```

Checklist:

- [ ] device ownership
- [ ] resource slicing
- [ ] derived capabilities
- [ ] revocation
- [ ] crash cleanup

---

# Phase 65. System Services

Potential native services:

- [ ] `*PopHub` — service discovery
- [ ] `*PopGraph` — graphics
- [ ] `*PopInput` — input routing
- [ ] `*PopAudio` — sound
- [ ] `*PopNet` — network
- [ ] `*PopFS` — filesystem
- [ ] `*PopPkg` — package manager
- [ ] `*PopLog` — logging
- [ ] `*PopBroker` — resource policy
- [ ] `*PopLaunch` — application launcher

None need to be kernel subsystems.

---

# Phase 66. Kernel Reduction Pass

Once replacements work in user space, check which operations still require Ring 0 privileges.

- [ ] shell
- [ ] filesystem naming
- [ ] file descriptors
- [ ] heap policy
- [ ] block cache
- [ ] networking
- [ ] framebuffer policy
- [ ] package logic
- [ ] application launcher
- [ ] driver management

Keep only mechanisms where privilege/isolation matters.

---

# Phase 67. \*PopCore Final Responsibilities

Long-term Ring 0 should primarily own:

- [ ] CPU privilege setup
- [ ] interrupt entry
- [ ] physical memory protection
- [ ] page-table enforcement
- [ ] context switching
- [ ] scheduling mechanism
- [ ] capability enforcement
- [ ] resource accounting
- [ ] interrupt routing
- [ ] MMIO/I/O protection
- [ ] DMA/IOMMU protection
- [ ] IPC mechanism
- [ ] timers/events mechanism
- [ ] boot-critical fallback infrastructure

Everything else becomes negotiable.

---

# Phase 68. Compatibility Layer

Only after native design is clear.

Possible compatibility personalities:

- [ ] `*PopCompat`
- [ ] POSIX-ish libc compatibility
- [ ] simple Unix path semantics
- [ ] eventually Linux source compatibility for selected software

Avoid binary Linux compatibility until much later unless it becomes specifically useful.

Popcorn's native API should remain first-class.

---

# Phase 69. Application Ecosystem

Build several native programs specifically to prove that Popcorn has value independent of Linux.

Examples:

- [ ] terminal
- [ ] text editor
- [ ] system monitor
- [ ] file browser
- [ ] graphical demo
- [ ] image viewer
- [ ] network client
- [ ] development utility
- [ ] package browser

At least some should use native capability APIs rather than compatibility wrappers.

---

# Phase 70. Development Environment

Long-term:

- [ ] compile programs on Linux/macOS
- [ ] `pop run` in QEMU
- [ ] deploy to USB
- [ ] serial debugger
- [ ] userspace crash traces
- [ ] symbol files
- [ ] package builder
- [ ] emulator integration

Eventually:

- [ ] compile Popcorn software from Popcorn itself

---

# Phase 71. Self Hosting

Far-future milestone:

- [ ] filesystem can host source tree
- [ ] compiler/runtime available
- [ ] linker available
- [ ] build system available
- [ ] build small Popcorn app on Popcorn
- [ ] build `*LibPop` on Popcorn
- [ ] build kernel components on Popcorn

---

# Phase 72. v1.0 Definition

Proposed release criteria

- [ ] GRUB boot
- [ ] native UEFI boot
- [ ] stable physical memory manager
- [ ] stable VMM
- [ ] stable preemptive scheduling
- [ ] Ring-3 isolation
- [ ] ELF applications
- [ ] user application runtime
- [ ] capability system
- [ ] capability delegation/revocation
- [ ] shared-memory IPC
- [ ] event mechanism
- [ ] ExoCore memory interface
- [ ] ExoCore resource interface
- [ ] `*LibPop`
- [ ] userspace shell
- [ ] userspace filesystem personality
- [ ] persistent storage
- [ ] network stack
- [ ] native application API
- [ ] package/application format
- [ ] real-hardware support on at least one target system
- [ ] no routine kernel crashes
- [ ] driver/application crash isolation
- [ ] documented `*PopABI`
- [ ] documented `*ExoABI`
- [ ] SDK capable of building third-party native programs

---

# Implementation order

- [ ] 1. Fix real-hardware storage writes
- [ ] 2. Fix PIC cascade configuration
- [ ] 3. Fix PIT polling time accounting
- [ ] 4. Verify `-mno-red-zone`
- [ ] 5. Build one normalized `*PopFrame` interrupt frame
- [ ] 6. Normalize ASM interrupt entry
- [ ] 7. Fix stack alignment before ASM → C calls
- [ ] 8. Move timer preemption to interrupt-frame context switching
- [ ] 9. Add `*PopTaskEntry` trampoline
- [ ] 10. Stress-test kernel multitasking
- [ ] 11. Clean GDT selector definitions
- [ ] 12. Add user code/data descriptors
- [ ] 13. Create separate per-task kernel stacks
- [ ] 14. Update `TSS.RSP0` during switches
- [ ] 15. Implement user-page mapping
- [ ] 16. Hard-code one Ring-3 test program
- [ ] 17. `iretq` into CPL3
- [ ] 18. Make a user protection fault kill only the user task
- [ ] 19. Repair `int 0x80`
- [ ] 20. Round-trip Ring 3 → Ring 0 → Ring 3
- [ ] 21. Implement `*PopCopyIn` / `*PopCopyOut`
- [ ] 22. Build `*PopRealm`
- [ ] 23. Load ELF64 from FAT32
- [ ] 24. Run two isolated ELF programs
- [ ] 25. Build minimal `*LibPop`
- [ ] 26. Introduce `*PopCap`
- [ ] 27. Put memory behind capabilities
- [ ] 28. Implement `*PopEvent`
- [ ] 29. Implement `*PopPort` IPC
- [ ] 30. Implement capability delegation
- [ ] 31. Implement capability revocation
- [ ] 32. Freeze `*ExoABI v0`
- [ ] 33. Move malloc policy into `*LibPop`
- [ ] 34. Move FD policy into `*LibPop`
- [ ] 35. Give filesystem raw `*PopBlock` resources
- [ ] 36. Start moving filesystem policy to Ring 3
- [ ] 37. Introduce service discovery
- [ ] 38. Move shell to Ring 3
- [ ] 39. Add ACPI/APIC
- [ ] 40. Expose safe IRQ/MMIO capabilities
- [ ] 41. Move one noncritical driver into Ring 3
- [ ] 42. Build `*PopNet`
- [ ] 43. Build `*PopGraph`
- [ ] 44. Build `*PopPkg` / `*PopManifest`
- [ ] 45. Reduce Ring-0 code into final `*PopCore`
