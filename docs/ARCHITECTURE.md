# Architecture

```mermaid
flowchart TB
  FW[UEFI firmware] --> LD[Loader: verifies kernel and modules against compiled-in Ed25519 keys, picks slot A or B]
  LD --> K[Capability microkernel: memory, IPC, scheduling, IRQ, DMA, supervision]
  K --> INIT[init: supervisor, restarts what dies]
  INIT --> NET[virtio-net driver]
  INIT --> BLK[virtio-blk driver]
  INIT --> NETD[netd: TCP/IP, TLS 1.3, HTTP routing]
  INIT --> ST[storaged: cache, FAT volume, per-sector AES-GCM]
  INIT --> APPD[appd: signed application loader and operator interface]
  NET <-->|shared memory| NETD
  BLK <-->|shared memory| ST
  NETD <-->|IPC| ST
  APPD --> APPS[Signed applications]
  KARM[ARM64 kernel and Apple stage0] -. same domains .-> INIT
```

| Part | Design |
|---|---|
| Loader | A UEFI application of about 380 KB. Reads slot metadata (two slots, CRC-protected, boot attempts counted), verifies the kernel and every module against a key table compiled into it, measures them into a TPM when present, builds one handoff structure and leaves boot services. A loader built with no key refuses everything |
| Kernel | About 19,000 lines for x86-64 long mode with SMP. Typed capabilities with rights that only shrink; synchronous IPC endpoints with capability transfer; notifications; shared-page bulk transfer; priority scheduling with per-CPU run queues; a seeded random generator that refuses to invent bytes without an entropy source; an optional IOMMU fence per PCI function |
| System calls | 33 calls in the ABI (spawn, send and receive, grant, map, retype, IRQ wait, DMA map, supervise and others) |
| Domains | Each driver and service is a separate address space holding only its granted capabilities. Image sizes: init 144 KB, network driver 98 KB, disk driver 102 KB, storage 330 KB, application loader 430 KB, network stack 4.8 MB |
| Network | smoltcp for DHCP, DNS, SNTP and TCP/UDP; rustls with a pure-Rust crypto provider for TLS 1.3; an ACME client; HTTP routing to installed applications |
| Storage | Block cache, partition probing, a FAT data volume, per-sector AES-GCM sealing, and boot-slot confirmation after the machine has stayed up |
| Updates | A/B slots with attempt counting: a slot that never confirms is abandoned by the loader |
| Applications | Signed WebAssembly or native applications compiled by the same compiler, installed through a token-protected operator interface |
| ARM64 and Apple silicon | A second kernel for AArch64, a stage0 for Apple's boot chain with position-independent self-relocation, and host-tested drivers (interrupt controller, USB host, HID trackpad, audio, power management, display protocol). QEMU passes; real hardware not yet |
| Dependency policy | Enforced by a tool on the resolved graph for four targets: permissive licences only, no `links` key or C build tool, no LLVM, Cranelift or rustc code-generation crates |

## Boot sequence
UEFI starts the loader; the loader verifies and loads; the kernel brings up APIC, HPET and SMP, enumerates PCI and starts
`init`; `init` starts drivers, then network, storage and application services; the network stack takes a DHCP lease and
serves on 80, 443 and 7; after stable uptime storage confirms the slot. A set of serial markers marks each stage and the
image-boot test script checks for them.
