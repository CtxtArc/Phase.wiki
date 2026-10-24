One line per release; the details, including what each release newly
rejects and why, are in the
[CHANGELOG](https://github.com/CtxtArc/Phase/blob/main/CHANGELOG.md).

| Version | Date | Theme |
|---|---|---|
| **3.0.0** | 2026-10-19 | Real boards: NUCLEO-F103RB (run on silicon) and NUCLEO-F401RE targets, `sync` that waits on the device's own register (`address … until`), `address_of(Dev.REG)`, IRQs named by CMSIS constants, `phase emit-c` for existing projects, `phase import-svd` |
| 2.4.0 | 2026-10-16 | Real (emulated) DMA on the MPS2 AN505's PL081; constants and bit operations, register arrays, `w1c`/`rc`/`rc_w0` fields, DMA addresses written from PHASE as checked hand-offs |
| 2.3.0 | 2026-10-16 | Interrupts hand buffers to `main` (`wait E for b`); register and interrupt code fuzzed; hover shows who owns a buffer |
| 2.2.0 | 2026-10-16 | Interrupts: `interrupt fn`, `event`, `signal`, `wait`, `critical` |
| 2.1.0 | 2026-10-13 | Programs across files (`import`), `device type`s, board files; the tutorial |
| 2.0.0 | 2026-10-13 | Register maps checked at every access, the Cortex-M3 target on QEMU, the language server |
| 1.4.0 | 2026-10-13 | Ring buffers: `rotate`, `split`/`join` for circular DMA |
| 1.3.0 | 2026-10-13 | Checked builds and the differential fuzzer; buffer types checked at call sites; length-generic parameters |
| 1.2.0 | 2026-10-12 | `read`/`write` parameters; `swap` for ping-pong buffering |
| 1.1.0 | 2026-10-12 | Errors with notes saying why; signatures that hand buffers to and from hardware |
| 1.0.0 | 2026-10-12 | First stable release: the guarantees stated precisely and pinned by tests |

PHASE follows [semantic versioning](https://semver.org/): a release that
rejects programs an earlier one accepted says so, and why — each newly
rejected program had a real bug.
