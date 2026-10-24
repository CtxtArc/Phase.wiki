What PHASE tracks, and what it guarantees for every program it accepts.
The syntax is on [Language Reference](Language-Reference); the precise
rules are in the
[specification](https://github.com/CtxtArc/Phase/blob/main/phase_specification.md),
§4.4.

## Domains: who owns a buffer

Every buffer has a *domain* — who may touch it right now:

| Domain | Owner | The CPU may use it? |
|---|---|---|
| `@RAM` | the CPU, ordinary memory | yes |
| `@STACK` | the CPU, function-local memory | yes |
| `@DMA` | a DMA engine, mid-transfer | no — `sync` it first |
| `@DEVICE` | an external device (ADC, radio, accelerator…) | no — `sync` it first |
| `@MMIO` | a memory-mapped register | yes, and every access is a side effect |

A buffer changes domain only at a **hand-off**, and PHASE follows it through
the program:

| Hand-off | To the hardware | Back to the CPU |
|---|---|---|
| Statement | `move b -> @DMA;` | `sync(b);` |
| A call whose signature says so | `start(dst: buffer<..> @RAM -> @DMA)` | `wait_done(b: buffer<..> @DMA -> @RAM)` |
| Writing its address to a DMA register | `volatile_write(Dma.DEST, address_of(b));` | `sync(b);` |
| An interrupt | — | `wait done for b;` |

Using a buffer the hardware owns, freeing it, returning from a function
while it's still out, or abandoning it at the end of a block are all
compile-time errors — with a note pointing at the hand-off.

## Views: read, write, borrow

- A parameter says what a function does with a buffer: `read`, `write`, or
  neither (assumed to write). A `read` buffer becomes a `const` pointer in
  C, so the C compiler holds the extern to it too.
- `let v = borrow b read;` takes a temporary view. Many read views, or one
  write view; while one is live the buffer can't be written, moved or
  freed; `release v;` ends it.
- One buffer passed twice to a call is an error unless every use is
  read-only.

## Lifetimes and types

- Nothing is used after `destroy`.
- No function returns, and no block ends, while hardware still owns one of
  its buffers or a borrow is still live.
- A buffer argument has exactly the element type and length the parameter
  asks for — or the parameter takes any length (`buffer<T, _>`) and is told
  the real one.

## Typestate: protocol steps

`state Packet { Received -> Decoded -> Validated }` makes a protocol part of
the type. A `Packet<Validated>` comes only from a function that returns
one — an annotation can't fake it — and each value is used exactly once, so
a packet can't skip validation or be processed twice.

## Branches and loops

- After `if`/`else`, both paths must leave each buffer in the same domain.
- A `while` body must leave every buffer exactly as it found it. That is
  what lets one pass of the checker cover any number of iterations.
  Streaming loops restore the invariant with `swap` (ping-pong buffers) or
  `rotate` (rings of three or more).
- `split ring into lo, hi;` gives each half of a circular DMA buffer its own
  owner; `join lo, hi into ring;` makes it whole again.

## Registers

A peripheral's register map is declared once (`device Uart0 @ 0x40004000
{ .. }`) and every access is checked against it: no misspelled register or
field, no write to a read-only register or read of a write-only one, no
value wider than its field, no index past the end of a register array, and
no field write that clears a flag it didn't mean to (`w1c`, `rc_w0`).
Accesses are `volatile` in the generated C, so they are never reordered or
removed. See [Registers and Interrupts](Registers-and-Interrupts).

## Interrupts

An `interrupt fn` is bound to its IRQ and tells the program something
happened by signalling an `event`; `wait E;` sleeps until it does. PHASE
rejects a field write that a handler could split in the middle (do it in
`critical { }`), a `wait` in handler code (it would never return), and a
`wait` for an event nothing signals. A handler can hand a buffer back:
`wait half_done for lo;`.

## What is trusted, not checked

PHASE can't see inside your C. An `extern fn` is trusted to touch only the
buffers it is given, not keep them, and really do what its signature says.
That contract is spelled out on [The C Boundary](The-C-Boundary), and
`phase build --checked` re-checks at run time everything it can
([Checked Builds and Fuzzing](Checked-Builds-and-Fuzzing)).
