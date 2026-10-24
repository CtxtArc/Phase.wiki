How the compiler is put together, and how to work on it. The design
rationale is in the
[specification](https://github.com/CtxtArc/Phase/blob/main/phase_specification.md),
Parts 6 and 7.

## The pipeline

```
source (.phase)
  → lexer        hand-written: source → tokens
  → parser       hand-written recursive descent: tokens → AST; imports loaded
  → analysis     names, domains, ownership and borrows, lifetimes, typestate,
                 branch and loop merges, device registers, interrupts
  → pir          AST → a flat per-function intermediate representation
  → codegen_c    PIR → readable C (+ a checked variant, + extern stubs)
  → cc           or arm-none-eabi-gcc for a board
```

Every check happens in `analysis`, in one pass over each function body
against the signatures it calls. The domain, borrow and typestate checks
are compile-time only: they add nothing to the generated C. What remains at
run time is `sync` (a real wait), `wait`/`signal` (event flags) and the
register accesses themselves.

Compiling to C rather than LLVM was deliberate: the effort goes into the
analysis, the output is readable and debuggable, and it slots into any
embedded toolchain.

## The workspace

| Crate | |
|---|---|
| `crates/ast` | the syntax tree, shared by everything; constant evaluation |
| `crates/lexer` | tokens |
| `crates/parser` | the parser, and the loader that follows `import`s |
| `crates/analysis` | every safety check; `interrupts.rs` follows the call graph from each handler |
| `crates/pir` | the intermediate representation and its builder |
| `crates/codegen_c` | C for host and board builds, the checked variant, and `--stub-externs` placeholders |
| `crates/driver` | the `phase` binary: the CLI, board builds, flashing, and the language server (`lsp.rs`) |
| `crates/fuzz` | `phase-fuzz`, with `regressions/` — every past finding |
| `crates/svd` | `phase import-svd`, with its own small XML reader |

| Directory | |
|---|---|
| `runtime/` | the C runtime: `phase_runtime.c/.h` (host waits), `phase_check.c/.h` (the runtime checker), one `*_extern.c` per example |
| `runtime/hw/` | bare-metal startup, vector table, linker scripts and board headers for each target |
| `examples/` | programs that pass; `devices/` board files; `embedding/` a vendor-style project; `bug_gallery/` one rejected program per rule |
| `editors/` | the VS Code extension, TextMate grammar, Vim syntax |
| `docs/` | the tutorial (generated), bug-gallery transcript (generated), CWE mapping, NUCLEO, embedding, boundary, SVD, real-boards notes |
| `scripts/` | the generators, the QEMU demo runner, the CMSIS check |
| `demos/m6_volatile_proof/` | proof, from real `-O2` assembly, that a C compiler deletes non-`volatile` register writes and PHASE's survive |

There are no external Rust dependencies.

## Building and testing

```sh
cargo build --release
cargo test --workspace
```

The tests include end-to-end builds that run real binaries and inspect real
`-O2` assembly; cross-compiles run on QEMU's MPS2 and STM32F4 models; a
sweep asserting every bug-gallery file fails with its documented error;
runtime-checker tests; a fuzzing pass replaying every past finding; and a
full language-server session over pipes. Tests that need the ARM toolchain
and QEMU skip themselves when those are missing (`PHASE_REQUIRE_HW_TOOLS=1`
makes that a failure).

## What CI runs

On every push
([`.github/workflows/ci.yml`](https://github.com/CtxtArc/Phase/blob/main/.github/workflows/ci.yml)):

- `cargo fmt --check` and `cargo clippy -D warnings`;
- the test suite, with the ARM toolchain and QEMU installed;
- the NUCLEO-F401RE board file against ST's CMSIS header, and the embedding
  example built from ST's files and run on QEMU
  (`scripts/check_against_cmsis.sh`);
- the volatile proof demo;
- 1,500 freshly fuzzed programs, on a new seed range each run;
- the editor grammar against every example;
- staleness checks: the tutorial and the bug-gallery transcript are
  regenerated from real compiler runs and must match what's committed.

## Generated documents

Two documents are produced by running the compiler, never typed by hand —
regenerate them after a change that affects output:

```sh
python3 scripts/render_tutorial.py      # docs/tutorial/README.md, from tutorial.template.md
./scripts/capture_bug_gallery.sh        # docs/bug_gallery_transcript.md
```

## Adding a rule

The pattern every rule so far has followed:

1. the check in `crates/analysis`, with unit tests for what it accepts and
   rejects;
2. a program in `examples/bug_gallery/` with an `// Expected:` header, and
   a row in `docs/security_mapping.md`;
3. the matching run-time check in `runtime/phase_check.c`, if it can be
   checked on one execution;
4. a construct in the fuzzer's generator that exercises it;
5. confirmation that the fuzzer catches the bug with the analyzer check
   removed;
6. the specification, the README and the CHANGELOG.
