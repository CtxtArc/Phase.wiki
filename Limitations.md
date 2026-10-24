PHASE is a focused compiler: its guarantees are precise and tested, and
its language is deliberately small. What it doesn't do is written down on
purpose, rather than left for someone to discover. The full rationale is
in the [README](https://github.com/CtxtArc/Phase#honest-scope) and the
[specification](https://github.com/CtxtArc/Phase/blob/main/phase_specification.md),
§4.4 and §10.

## Trust

- **`extern fn` bodies are trusted.** PHASE checks every call against an
  extern's signature but can't see inside the C. A buggy extern can break
  any guarantee — the same contract as `unsafe` in Rust. See
  [The C Boundary](The-C-Boundary).
- **The runtime checker and the fuzzer cover buffers, typestate, registers
  and interrupts.** Plain struct entities are checked statically, not at
  run time; the fuzzer uses three buffer types, one typestate machine and
  one device.

## The language

- **Analysis is per function**, against the signatures it calls. Whatever a
  signature doesn't declare (`@RAM -> @DMA`), the function must undo before
  it returns.
- **Expressions are a small subset**: names, literals, constants,
  comparisons, arithmetic, bit operations and `volatile_read`. No `&&`,
  `||`, `!`, unary minus or `%`; no calls inside conditions; `return` takes
  a plain name.
- **Assignment is for scalar locals.** Buffers and entities change hands
  through `move`, `sync`, `borrow` and `destroy`, and can't be copied or
  shadowed.
- **No indexing** except a register array's, and that index must be a
  constant. Buffers are handed around whole; the C side does the indexing.
- **Loops are checked by invariant**: a `while` body must leave every buffer
  exactly as it found it. A ring advanced by a run-time index isn't
  expressible yet.
- **`split` cuts into equal, fixed slices**, of locals only.
- **Unannotated parameters are assumed to write.** Mark your externs `read`
  where they only read.
- **Imports share one namespace**: no modules, qualified names or private
  items.

## Interrupts

- **One priority level**: handlers don't preempt each other.
- **Events are flags, not counters**: two signals before a `wait` count as
  one.
- **Handlers have no parameters, and there are no globals**: a handler
  hands `main` a buffer only through an event (`wait E for b`). That an event
  gives back the right buffer is checked by name within a function.
- **A host build has no interrupt sources**: each `wait` runs every handler
  once.

## Hardware

- **One board has run PHASE on silicon**: the NUCLEO-F103RB, with its blink
  program. The NUCLEO-F401RE's DMA and ADC programs are written and
  QEMU-tested, and await a board. The MPS2 boards are QEMU models.
- **`sync` waits on the device itself** only for a buffer handed over
  through an `address … until` register. One handed over by a C extern
  waits on a stand-in.
- **`@DMA` is one domain**: PHASE doesn't tell two DMA streams apart at
  compile time, so reprogramming a stream that still owns a buffer isn't
  caught.
- **No caches, memory regions or static buffers yet**: buffers live on the
  stack, and Cortex-M7 cache maintenance isn't done. The list of what real
  boards still need is
  [`docs/real_boards.md`](https://github.com/CtxtArc/Phase/blob/main/docs/real_boards.md).

## Tooling

- The language server has no completion or rename.
- No LLVM backend: PHASE compiles to readable C, on purpose.
- The VS Code extension has been tested from source, not as an installed
  `.vsix`.
