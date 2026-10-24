A static checker is only as good as its rules. PHASE checks itself two
ways: a runtime checker that knows nothing about the analyzer, and a fuzzer
that pits the two against each other. Details and results are in the
[specification](https://github.com/CtxtArc/Phase/blob/main/phase_specification.md),
§6.7.

## Checked builds

```sh
phase build --checked examples/ping_pong.phase
./build/ping_pong-checked
```

`--checked` writes `<stem>.checked.gen.c` and a `<stem>-checked` binary
(the normal build is left alone) in which every ownership rule is verified
on the path the program actually takes:

- a shadow state per buffer — size, domain, borrows, split — and per
  typestate value — state, consumed — checked at every move, sync, borrow,
  call, swap, rotate, split, join and scope exit;
- every register access against its declared map;
- every `wait` against where it may run, and every field write against the
  interrupt handlers: it runs them between the read and the write, and
  catches a write they would lose.

A violation prints `PHASE runtime check failed: …` and exits with status
**70**. The checker never reasons about branches or loops — it only watches
one execution — so it is independent of the static analysis. A program
`phase check` accepts should never trip it; if one does, the analyzer has a
hole.

Checked builds are host-only (the checker reports through libc), and
combine with `--stub-externs` to check a program before its C exists:

```sh
phase build --checked --stub-externs --run my_program.phase
```

Plain struct entities that aren't typestate values are checked statically
but not tracked at run time.

## Differential fuzzing

```sh
cargo run --release -p phase_fuzz -- --count 1000
```

```
1000 programs generated, 437 accepted by `phase check` (0 more only with warnings, not run), 0 soundness violations, 0 pipeline failures
```

`phase-fuzz` generates random programs — buffers of three types with fixed
and generic lengths, typestate values, borrows, rotations, nested splits,
and a device with interrupt handlers, events, waits, buffer hand-offs and
critical sections — builds every program the analyzer accepts in checked
mode, and runs each down several paths. An accepted program that trips a
runtime check is a **soundness violation**: the analyzer let through
something it shouldn't have.

| Option | Default | |
|---|---|---|
| `--count N` | 200 | programs to generate |
| `--seed S` | 1 | first seed (program *i* uses `S + i`) |
| `--runs R` | 4 | runs per accepted program, down different paths |
| `--chaos P` | 0.08 | probability that a step ignores the ownership model (more rejected programs, more edge cases) |
| `--out DIR` | `fuzz-findings` | where findings are saved, with their seed |
| `--print SEED` | | print the program a seed generates, and exit |

It exits with status 1 if anything was found. CI fuzzes a fresh range of
seeds on every push, and every past finding is replayed by the test suite
(`crates/fuzz/regressions/`).

## Does it find bugs?

Yes, both kinds:

- **Real ones.** Its first runs found two analyzer holes — a buffer left
  DMA-owned at the end of an `if` block, and `swap` across blocks leaving a
  dangling name (now bug-gallery #25 and #26) — a code generation bug, and
  false alarms in the checker itself.
- **Planted ones.** Each rule family has been tested by removing one
  analyzer check at a time and fuzzing: with a fixed hole put back, it
  reported 8 violations in the first 1,000 programs that the real analyzer
  passes cleanly. The same was done for buffer types, typestate, split and
  join, registers and interrupts.

What the fuzzer covers is listed honestly in §6.7: three buffer types, one
typestate machine and one device. Its silence is strong evidence for the
rules it exercises, not a proof of everything.
