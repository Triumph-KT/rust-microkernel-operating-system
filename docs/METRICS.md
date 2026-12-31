# Metrics

Counts of 2026-12-31 from the source tree; run results are dated as shown. The 2026-11-19 results were measured by
compiling on a laptop and running tests on a lab desktop; the compiler has since changed.

## Size
| Measure | Value |
|---|---|
| Commits | 553 (2026-11-11 to 2026-12-04) |
| Rust lines: x86-64 kernel / ARM64 kernel | 19,138 / 16,394 |
| Rust lines: loader and Apple stage0 / drivers / services | 8,991 / 3,991 / 19,862 |
| Rust lines: support libraries / tools | 38,086 / 6,966 |
| Test attributes in the repository, compiler included | about 1,556 |

## Boot and run (2026-11-19)
| Check | Result |
|---|---|
| Image boot script on a signed image | passes: loader, init, network, HTTP, echo, TLS 1.3 handshake, slot confirmed, files |
| 20-minute soak (HTTP, HTTPS, echo, an application; a round about every 1.3 s) | 1,020 of 1,020 rounds correct; 3,106 HTTP requests; 0 kernel faults; no domain restart |
| Two hard power-offs and restarts | application and boot slot survive |
| Echo loop | 300 of 300 connections |
| Hosted unit tests of the support libraries, compiled by the project's compiler | 90 of 90 |
| Loader size | about 380 KB |
| Guest | 1 vCPU, 2 GiB RAM, 8 GiB disk |

## What each check costs (2026-11-19)
| Check | Time |
|---|---|
| Kernel build, incremental / clean | about 7 s / about 1 min |
| Loader build, clean | 1 to 2 min |
| One program compiled and run remotely | 3 to 8 s |
| Hosted library tests, clean | about 6 min (about 5 is compiling dependencies) |
| Clean full image build | 50 to 95 minutes |

## Apple silicon (2026-12-03 to 2026-12-04)
Stage0, kernel start, interrupt controller, timer, inter-processor interrupts and secondary-core start pass on an
emulated ARM machine, including a two-CPU boot. About 20 hardware-driver crates (USB, HID gestures, audio, power) are
tested against register models on the host. Nothing has run on a Mac.
