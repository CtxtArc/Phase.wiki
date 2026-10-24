`phase --help` prints the same, briefly.

## Commands

| Command | Does |
|---|---|
| `phase check <file>` | parse and run every analysis; no code generated |
| `phase build <file>` | check, lower to C, compile (with `cc`, or the ARM toolchain for a board) |
| `phase emit-c <file>` | check, then write the C for another project's build ([Embedding](Using-PHASE-in-an-Existing-Project)) |
| `phase import-svd <file.svd>` | print a board file for a chip ([Board Files from SVD](Board-Files-from-SVD)) |
| `phase lsp` | the language server, on stdin/stdout ([Editor Support](Editor-Support)) |
| `phase --dump-tokens <file>` | the token stream |
| `phase --dump-ast <file>` | the parsed syntax tree |
| `phase --dump-pir <file>` | check, then the lowered intermediate representation |
| `phase --version`, `phase --help` | |

Options can go anywhere on the line: `phase --error-format=short check f.phase`.

## Options

| Option | For | |
|---|---|---|
| `--error-format=human\|short` | all | rustc-style snippets (default), or one `file:line:col: error: message` line each |
| `--color=auto\|always\|never` | all | colored errors; `auto` colors only a terminal and respects `NO_COLOR` |
| `--target=TARGET` | `build` | `host` (default), `mps2-an385`, `mps2-an505`, `nucleo-f401re`, `nucleo-f103rb` — see [Targets](Targets) |
| `--run` | `build` | run the result: the host binary, the `.elf` on QEMU, or flash a NUCLEO and show its console |
| `--checked` | `build` | runtime-checked build: `<stem>.checked.gen.c` and `<stem>-checked` (host only) |
| `--stub-externs` | `build` | generate placeholder externs instead of requiring `runtime/<stem>_extern.c` (host only) |
| `--out-dir=DIR` | `emit-c` | where to write the C (default: next to the source) |
| `--only=A,B,…` | `import-svd` | just these peripherals (any case) |

## What `build` writes

`phase build` finds the runtime — `$PHASE_RUNTIME_DIR`, else the nearest
`runtime/` directory (one containing `phase_runtime.h`) above the source
file, else above the current directory — and writes into `build/` next to
it:

| Target | Files |
|---|---|
| host | `<stem>.gen.c`, `<stem>.gen.h`, the binary `<stem>` |
| host, `--checked` | `<stem>.checked.gen.c`, `<stem>-checked` |
| host, `--stub-externs` | also `<stem>.stubs.c` |
| MPS2 | `<stem>.elf` |
| NUCLEO | `<stem>.elf`, `<stem>.bin` |

The externs come from `runtime/<stem>_extern.c` — for a board,
`runtime/hw/<stem>_extern.c` first, if it exists.

## Environment variables

| Variable | |
|---|---|
| `PHASE_RUNTIME_DIR` | the runtime directory, instead of searching for it |
| `PHASE_STUB_SEED` | seeds the values `--stub-externs` placeholders return |
| `PHASE_ARM_CC` | the ARM cross compiler (default `arm-none-eabi-gcc`) |
| `PHASE_ARM_OBJCOPY` | its objcopy, for NUCLEO `.bin` files |
| `PHASE_QEMU` | `qemu-system-arm`, for MPS2 `--run` |
| `PHASE_SERIAL` | a NUCLEO's serial port, for `--run` |
| `PHASE_RUN_TIMEOUT` | seconds `--run` waits for a NUCLEO program to finish (default 30) |
| `NO_COLOR` | no colors with `--color=auto` |
| `PHASE_REQUIRE_HW_TOOLS` | test suite: fail, rather than skip, when the ARM toolchain or QEMU is missing |

## Exit status

| Status | |
|---|---|
| 0 | the program was accepted (and built, and ran, as asked) |
| 1 | rejected, or a build step failed |
| *the program's* | `--run` passes on the status of the program it ran |
| 70 | a `--checked` binary caught a violation at run time |
