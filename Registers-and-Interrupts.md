How a PHASE program drives a peripheral: its register map, the accesses
checked against it, interrupts, and DMA hand-offs through registers. The
rules in full are in the
[specification](https://github.com/CtxtArc/Phase/blob/main/phase_specification.md),
§3.7 and §3.16.

## A register map

```phase
device Uart0 @ 0x40004000 {
    DATA:  read write u32 @ 0x00 { BYTE: bits 0..=7 }
    STATE: read u32 @ 0x04 { TXFULL: bit 0, RXFULL: bit 1 }
    CTRL:  read write u32 @ 0x08 = 0 { TX_EN: bit 0, RX_EN: bit 1 }
}
```

Each register is

```
NAME[count]: ACCESS TYPE @ OFFSET [step STRIDE] [= RESET] [address [until REG.FIELD == N]] [{ FIELDS }]
```

| Part | |
|---|---|
| `ACCESS` | `read`, `write`, or `read write` |
| `TYPE` | `u8`, `u16` or `u32` |
| `@ OFFSET` | bytes from the device's base address; aligned to the register's size |
| `= RESET` | the value after reset (a host build starts the simulated register there) |
| `{ FIELDS }` | `NAME: bit N` or `NAME: bits LO..=HI`, comma-separated; a field may add `w1c`, `rc` or `rc_w0` |
| `NAME[count] … step S` | an array of registers, element `n` at `OFFSET + n * S` (`step` defaults to the register's size) |
| `address` | holds a memory address (a DMA source or destination) — see below |

A register's elements, its fields and the devices themselves may not
overlap; PHASE checks all of it.

## Accessing registers

```phase
fn send(c: u32) {
    while volatile_read(Uart0.STATE.TXFULL) == 1 {
    }
    volatile_write(Uart0.DATA, c);
}

fn main() {
    volatile_write(Uart0.CTRL.TX_EN, 1);       // a field: read, change, write back
    let s: u32 = volatile_read(Uart0.STATE);   // a whole register
    send(72);
}
```

Every access becomes a `volatile` access in C, so the C compiler never
drops or reorders it. PHASE rejects:

- a misspelled register or field;
- a write to a `read` register, a read of a `write` one, and a field write
  to a write-only register (writing a field reads the register first);
- a literal or constant value that doesn't fit its field or register;
- an array register without an index, a single register with one, or an
  index out of range (indexes must be constants);
- a field write that would clear another flag by accident (next section).

## Flags with side effects: `w1c`, `rc`, `rc_w0`

Status flags often clear when written: `w1c` (writing 1 clears it, as in
interrupt status registers), `rc_w0` (writing 0 clears it, as in STM32 `SR`
registers), or `rc` (reading clears it).

```phase
device Uart @ 0x40004000 {
    INT: read write u32 @ 0x0C { TX: bit 0 w1c, RX: bit 1 w1c, IRQ_EN: bit 4 }
}
```

Writing one field of `INT` reads the register and writes the rest back —
writing a 1 back to every flag that was set, clearing interrupts nobody
handled. PHASE rejects that field write; write the whole register instead:

```phase
volatile_write(Uart.INT, 1 << 1);     // clears RX, and only RX
```

## Shared layouts and board files

A chip has several copies of a peripheral. Declare the layout once and an
instance per copy:

```phase
device type Uart {
    DATA:  read write u32 @ 0x00;
    STATE: read u32 @ 0x04 { TXFULL: bit 0 }
}

device Uart0: Uart @ 0x40004000;
device Uart1: Uart @ 0x40005000;
```

A board's devices live in a file programs `import` (paths are relative to
the importing file). The repository has four:

| Board file | Board |
|---|---|
| [`mps2_an385.phase`](https://github.com/CtxtArc/Phase/blob/main/examples/devices/mps2_an385.phase) | ARM MPS2 AN385 (QEMU) |
| [`mps2_an505.phase`](https://github.com/CtxtArc/Phase/blob/main/examples/devices/mps2_an505.phase) | ARM MPS2 AN505 (QEMU), with PL081 DMA |
| [`nucleo_f401re.phase`](https://github.com/CtxtArc/Phase/blob/main/examples/devices/nucleo_f401re.phase) | ST NUCLEO-F401RE — checked against ST's CMSIS header |
| [`nucleo_f103rb.phase`](https://github.com/CtxtArc/Phase/blob/main/examples/devices/nucleo_f103rb.phase) | ST NUCLEO-F103RB |

For another chip, start from its SVD file: [Board Files from SVD](Board-Files-from-SVD).

## DMA hand-offs through registers

A DMA engine learns where a buffer is from an address register. Declare
those registers `address`, and writing a buffer's address there *is* the
hand-off, checked like `move`:

```phase
device Dma @ 0x40026000 {
    CR[2]:   read write u32 @ 0x10 step 0x18 { EN: bit 0, TCIE: bit 4 }
    NDTR[2]: read write u32 @ 0x14 step 0x18 { NDT: bits 0..=15 }
    PAR[2]:  read write u32 @ 0x18 step 0x18 address until CR.EN == 0;
    M0AR[2]: read write u32 @ 0x1C step 0x18 address until CR.EN == 0;
}

device Adc @ 0x40012000 {
    DR: read u32 @ 0x4C { DATA: bits 0..=15 }
}

extern fn show(b: read buffer<u16, 16> @RAM);

fn main() {
    buffer<u16, 16> samples @RAM;
    volatile_write(Dma.PAR[0], address_of(Adc.DR));      // a register: no hand-off
    volatile_write(Dma.M0AR[0], address_of(samples));    // samples: the engine's now
    volatile_write(Dma.NDTR[0], 16);
    volatile_write(Dma.CR[0], 1 << 0);
    sync(samples);                                       // until Dma.CR[0].EN == 0
    show(samples);
}
```

- `address_of(buf)`: `buf` must be the CPU's — in `@RAM`, not borrowed —
  and is `@DMA` from that statement on. Touching it before it comes back is
  an error.
- `address_of(Dev.REG)`: a peripheral register as the source or
  destination of a transfer. Nothing changes hands.
- An `address` register takes only `address_of(..)` or `0`, and must be a
  writable `u32` with no fields.
- `until REG.FIELD == N` says when the device is done with the memory.
  `sync(buf)` then waits on exactly that, reading the device's own
  register; element `n` of an array waits on element `n` of `REG`. Without
  `until`, `sync` falls back to the runtime's wait.

## Interrupts

```phase
event tick;

interrupt fn on_timer0() @ irq 8 {
    volatile_write(Timer0.INT.PENDING, 1);   // acknowledge
    signal tick;
}

fn main() {
    …
    wait tick;            // sleep until a handler signals tick, then clear it
}
```

- A handler takes no parameters, returns nothing, and is never called by
  the program. Each IRQ (0–239) has at most one handler.
- The IRQ may be a constant: `@ irq TIM2_IRQn`. A constant named
  `<Name>_IRQn`, as in CMSIS, also emits the handler as `<Name>_IRQHandler`,
  the name a vendor's startup file gives that vector.
- `critical { … }` runs a block with interrupts off.
- An event is a flag: two signals before a `wait` count as one.

PHASE rejects:

- a **field write** (read-modify-write) to a register a handler also
  writes, outside `critical` — the handler's write could land in between
  and be lost;
- a **`wait` in handler code**, or in anything a handler calls — the
  interrupt that would end it can't run;
- a `wait` inside `critical`, a `return` inside `critical`, and a `wait`
  for an event nothing signals.

### Handing buffers back from an interrupt

```phase
wait half_done for lo;     // the interrupt that signalled half_done hands lo back
wait copied for src, dst;  // several at once
```

Like `sync`, the buffers must be the hardware's at that point. Within one
function an event always hands back the same buffers, so taking the wrong
half of a circular buffer on a half-transfer interrupt is caught.

## On the host

A host build has no hardware: registers are simulated in memory, and each
`wait` runs every handler once, as if its interrupt had just arrived. To
make the simulated hardware do something — set a flag, complete a
transfer — define `phase_sim_hardware()` in your extern C file; it runs
before the handlers and while `sync` polls an `until` condition. See
[Writing Externs](Writing-Externs).
