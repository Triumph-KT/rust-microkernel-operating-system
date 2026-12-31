# SilikOS

A capability microkernel operating system written entirely in Rust, with every service in an isolated user-space domain,
built by its own Rust compiler (the toolchain is documented separately as [SilikC](https://github.com/Triumph-KT/rust-compiler-toolchain)).

**Demo video:** coming soon

The source code is private. This repository documents the design, decisions, problems and measurements.

## Maturity, stated honestly
A server-edition milestone, not a release. 553 commits between 2026-11-11 and 2026-12-04.
- Runs: a signed x86-64 disk image, compiled by the project's own compiler, boots through UEFI, serves HTTP, HTTPS
  (TLS 1.3) and echo, stores files, confirms its boot slot, and runs signed applications. It ran as a virtual machine on a
  lab desktop; a 20-minute soak completed 1,020 of 1,020 request rounds with no kernel fault (2026-11-19).
- Evidence is dated 2026-11-19. The compiler changed afterwards and no rebuild or boot of the image with the newer compiler
  is recorded.
- ARM64 and Apple-silicon support is built and tested on an emulator (a two-CPU boot) and on host-side models; it has
  never run on a real Mac.
- A desktop shell boots on an emulator (2026-12-04); the mobile edition and the browser are planned.

## Design in one paragraph
There is no root user, no general shell and no global filesystem. A machine is a signed disk image plus signed
applications. The kernel hands out typed capabilities (frames, endpoints, interrupts, device windows, DMA windows); each
driver and service is a separate domain that holds only what it was granted, and a supervisor restarts what dies.

## Stack
Rust only (stable 1.99.1; no C, no C++, no LLVM, no Cranelift in the toolchain) · UEFI · x86-64 and AArch64 · smoltcp ·
rustls · Ed25519 signing · WebAssembly application runtime · QEMU and OVMF for tests

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)
