An `extern fn` is a function you write in C: the filtering, parsing,
checking — anything PHASE doesn't need to see inside. PHASE checks every
call against its signature and generates the prototype; you write the body.

## Where the C goes

For a program `src/radio.phase`, `phase build` links
`runtime/radio_extern.c` from the `runtime/` directory it found (see
[Installation](Installation)). For a board target it first looks for
`runtime/hw/radio_extern.c`, so a board can have its own version; the C
must then be freestanding (no `printf` — there's no libc).

If the file is missing, the build stops and names it. To try a program
before writing any C, `--stub-externs` generates placeholder bodies that
print each call; scalar results come from a pseudo-random generator seeded
by `PHASE_STUB_SEED`, so different seeds take different paths:

```sh
phase build --stub-externs my_program.phase
PHASE_STUB_SEED=3 ./build/my_program
```

## The prototypes

Include the generated header, `<stem>.gen.h`; its prototypes are the
contract.

| PHASE parameter | C parameter(s) |
|---|---|
| `x: u32` | `uint32_t x` (and so on for every scalar; `f32` is `float`, `f64` `double`) |
| `dst: write buffer<f32, 256> @RAM` | `float* dst, size_t dst_len` |
| `src: read buffer<f32, 256> @RAM` | `const float* src, size_t src_len` |
| `x: read buffer<f32, _> @RAM` | `const float* x, size_t x_len` — the real length |
| `p: Packet<Decoded>` | `Packet p` (the entity's struct, by value) |
| `-> f32`, `-> Packet<Validated>` | the return type |

For example:

```phase
extern fn fill(dst: write buffer<f32, 256> @RAM);
extern fn average(src: read buffer<f32, 256> @RAM) -> f32;
```

```c
void fill(float* dst, size_t dst_len);
float average(const float* src, size_t src_len);
```

A `read` buffer is a `const` pointer, so writing through one is a C compiler
error — the one part of the contract C can check for you.

## Host and board in one file

`PHASE_TARGET_HW` is defined when building for a board:

```c
#include "nucleo_blink.gen.h"

#ifdef PHASE_TARGET_HW
#include "phase_hw.h"

void report(uint32_t n) {
    phase_hw_puts("tick ");
    phase_hw_put_u32(n);
    phase_hw_puts("\n");
}
#else
#include <stdio.h>

void report(uint32_t n) {
    printf("tick %u\n", (unsigned)n);
}
#endif
```

`phase_hw.h` gives externs the board's console on every board target:
`phase_hw_putc`, `phase_hw_puts`, `phase_hw_put_u32`.

## Registers from C

The generated header names every device and field, prefixed:

| PHASE | C |
|---|---|
| `device Dma2: Stm32Dma @ …` | `PHASE_DEV_Dma2->CR_0` (element 0 of `CR[8]`) |
| field `Stm32Dma.CR.EN` | `PHASE_Stm32Dma_CR_0_EN_Pos`, `PHASE_Stm32Dma_CR_0_EN_Msk` |

The short forms (`Dma2->CR_0`, `Stm32Dma_CR_0_EN_Msk`) are aliases, defined
unless `PHASE_NO_SHORT_NAMES` is — define it next to a vendor's CMSIS header.

## Playing the hardware on the host

A host build has no DMA engine or timer. Define `phase_sim_hardware()` in
your extern file and it runs whenever the program waits: before every
interrupt handler is run for a `wait`, and between two reads while `sync`
polls a register's `until` condition. Set the flags a handler tests,
complete a transfer, clear an enable bit:

```c
#ifndef PHASE_TARGET_HW
/* DMA2 stream 0, simulated: copy, then clear EN as the real stream does. */
void phase_sim_hardware(void) {
    phase_devtype_Stm32Dma_regs *dma = PHASE_DEV_Dma2;
    if (!(dma->CR_0 & PHASE_Stm32Dma_CR_0_EN_Msk)) {
        return;
    }
    const uint32_t *from = phase_addr_get(&dma->PAR_0);
    uint32_t *to = phase_addr_get(&dma->M0AR_0);
    for (uint32_t i = 0; i < dma->NDTR_0; i++) {
        to[i] = from[i];
    }
    dma->NDTR_0 = 0;
    dma->CR_0 &= ~PHASE_Stm32Dma_CR_0_EN_Msk;
    dma->LISR |= 1u << PHASE_Stm32Dma_LISR_TCIF0_Pos;
}
#endif
```

`phase_addr_get(&register)` (from `phase_runtime.h`) returns the pointer a
program wrote with `address_of(..)` — a host's pointers are wider than a
32-bit register, so the runtime keeps them. Without a `phase_sim_hardware`,
a `sync` whose condition never comes true stops the program with a message
rather than hanging.

Working examples: `runtime/nucleo_dma_copy_extern.c` (DMA2 copies),
`runtime/nucleo_adc_dma_extern.c` (an ADC), `runtime/circular_dma_extern.c`
(half-transfer interrupts), `runtime/dma_stream_extern.c` (the PL081).

## The rules

PHASE trusts an extern to touch only the buffers it is given and within
their length, keep no pointer after it returns, and really do what its
signature says — a `@RAM -> @DMA` parameter has started a transfer; a
`-> Packet<Validated>` result is validated. The full contract, in both
directions, is [The C Boundary](The-C-Boundary).
