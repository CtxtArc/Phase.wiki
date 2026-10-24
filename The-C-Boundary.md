PHASE checks every hand-off it can see. What it can't see — the inside of
your C — it has to trust. These are the promises the C side keeps so that
PHASE's guarantees hold. The canonical version is
[`docs/boundary.md`](https://github.com/CtxtArc/Phase/blob/main/docs/boundary.md).

## PHASE calling C: an `extern fn` promises

1. **It touches only what it is given** — only the buffers passed to it,
   only within their length (`<name>_len`), and only as the parameter
   says. (`read` buffers are `const`; that part the C compiler checks.)
2. **It keeps nothing.** No pointer to a buffer survives the call — no
   global, static or queue — unless the parameter hands the buffer to the
   hardware (next rule).
3. **A domain change in its signature is true.** `b: write buffer<..> @RAM
   -> @DMA` means a transfer into `b` has started when the call returns; a
   parameter without `->` means no hardware is using the buffer when it
   returns.
4. **Typestate results are true.** `-> Packet<Decoded>` returns a packet
   that really is decoded.
5. **It doesn't race the interrupt handlers.** Writes to a register a PHASE
   handler also writes happen with interrupts off, and flags that clear on
   write (`w1c`, `rc_w0`) are never written field by field.
6. **It doesn't wait, and doesn't call back** into PHASE functions or touch
   the program's event flags (`phase_event_*`).

## C calling PHASE

`phase emit-c` declares the program's functions in the generated header so
your C can call them ([Using PHASE in an existing project](Using-PHASE-in-an-Existing-Project)). The
caller promises what PHASE would have checked:

1. **Buffers passed in are the CPU's** — not in a transfer, not borrowed —
   and at least as long as the declared length.
2. **A buffer a function hands to the hardware stays untouched** until
   PHASE code hands it back. After `copy_lo(src, …)` with `src: … @RAM ->
   @DMA`, don't touch `src` until the program's `wait`/`sync` has run.
3. **No two arguments overlap**, unless both are `read`.
4. **Not from an interrupt handler**, unless the function is written for it
   — a PHASE function may `wait`, which never returns in handler code.

## What checked builds still verify

`phase build --checked` re-checks at run time what it can at the boundary:
each argument's domain and size against what the callee is told, aliasing
between arguments, and the domain change a signature declares. It can't see
inside the C, so rules 1, 2, 5 and 6 of the first list stay promises — the
same contract as `unsafe` code in Rust.

## The runtime's promises

| Function | Provided by | Promise |
|---|---|---|
| `sim_dma_wait`, `sim_device_wait` | `runtime/phase_runtime.c` (host), `runtime/hw/phase_runtime_hw.c` (boards) | `sync` returns only when the hardware is done |
| `phase_addr_set`, `phase_addr_get` | `phase_runtime.h` | an address register holds the buffer's address |
| `phase_sim_hardware` (optional) | your extern file, host builds | plays the hardware |

On a board, `sync` on a buffer handed over through an `address … until`
register waits on that device's own register. One handed over by a C extern
still waits on a stand-in — the console draining — because PHASE doesn't
know which engine has it. There, `wait E for b` on the engine's interrupt
is exact.

## Outside PHASE's view entirely

- Memory the program doesn't declare: a C global handed to a DMA engine
  from C is invisible to PHASE.
- Caches: on a Cortex-M7, the CPU and a DMA engine can see different
  contents of the same buffer. The supported boards have no data cache.
- Interrupt priorities and nesting: PHASE models one priority level.
