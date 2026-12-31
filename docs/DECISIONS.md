# Key decisions

| Decision | Why | Trade-off accepted |
|---|---|---|
| Capability microkernel, services in user space | A fault in a driver or service cannot reach another domain; each holds only what it needs | Message passing overhead; more moving parts than a monolithic kernel |
| Rust only, no C, no Linux code | Memory safety through the whole image and one toolchain | Every driver and protocol stack is written or vetted by hand |
| Build the image with the project's own compiler | Proves the compiler on a large real program and removes a dependency on `rustc` code generation | Compiler bugs show up as wrong images; booting found six (see Challenges) |
| No root user, no shell, no on-box configuration | A machine is a signed image plus signed apps; nothing to log into or drift | Debugging uses a serial log and a signed operator console design; an operator interface exists for applications |
| Loader verifies every module against compiled-in keys | An unverified image does not run | A key rotation means a new loader |
| A/B boot slots with attempt counting | A bad update is rolled back by the loader without a person | Disk space for two slots |
| TLS, DNS and TCP/IP in a user-space domain with no device capability | A bug in the stack cannot touch hardware | One IPC hop between driver and stack, one memory copy per packet |
| Per-sector AES-GCM sealing in the storage domain | Data at rest encrypted by design | Cost per sector |
| Own bootloader for Apple silicon, no m1n1 or Asahi code | The OS owns its whole boot path; No m1n1 or Asahi code copied; hardware facts were read from Linux, m1n1 and Asahi sources | Large amount of driver work done against models before any real machine |
| Test hardware drivers against register models on the host | Drivers can be developed and regression-tested with no Mac | A model can be wrong; real hardware remains the judge |
| Licences limited to permissive ones | The OS can ship as a proprietary product | Some well-known crates are excluded or rewritten |
| Record what each check costs and run the cheapest one | A clean image build is 50 to 95 minutes | Discipline: do not rebuild the image to check a one-line fix |
