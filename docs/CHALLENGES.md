# Problems faced and how they were solved

Compiling a program is not running it. Each of these compiled cleanly and went wrong only when the image booted. Each now
has a regression test (2026-11-19).

### 1. The loader returned before printing anything
`extern "efiapi"` used the System V calling convention, but firmware calls in Microsoft x64. A module that defines
`efi_main` is now compiled in Microsoft x64 throughout.

### 2. Status values read through a pointer
A one-scalar `repr(transparent)` wrapper was treated as an aggregate. Such wrappers are passed and returned as the scalar.

### 3. The kernel received a null handoff
A function pointer carried no calling convention in the compiler's types. The loader now enters the kernel through an
inline assembly call that sets the handoff register.

### 4. Disk encryption refused every sector
The constant evaluator wrapped `1 << 36` to 32 bits. Untyped literal arithmetic now keeps the width of its context.

### 5. The network stack page-faulted building its TLS configuration
A cast of an `Arc<T>` to `Arc<dyn Trait>` lowered as an enum-discriminant cast and lost the vtable. A cast whose operand
already has the target type is now a copy.

### 6. Echo stopped after four connections
A genuine product bug, not a compiler bug: a socket the peer had finished stayed in CLOSE-WAIT. The stack now closes its
side. Echo then passed 300 of 300 connections (it failed on the 5th before).

### 7. A CPU respawn race on Apple silicon
Bringing up secondary cores had a respawn race, fixed with per-core settings on 2026-12-04, together with USB ports
working end to end on the emulator and host models.

### 8. IOMMU and user device maps
Two defects found while enumerating USB in a driver domain on x86-64: write permission in the IOMMU's page tables and
user-space mappings of device memory. Both fixed on 2026-12-03.

### 9. Remote testing that kept dropping
Running the whole conformance suite in one command over a long-lived connection lost the run each time the connection
closed. The test procedure now loops directory by directory with retries, and the docs say what each check costs so no
one reruns a ten-minute suite for a one-line change.

### 10. Not yet solved
The compiler does not yet compile itself: staged builds ran 28 times (2026-11-19 and 11-20) and stopped at closures in
constant initialisers. Apple-silicon bring-up awaits a real machine.
