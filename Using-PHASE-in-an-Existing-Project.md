PHASE doesn't have to own your build, startup code or `main`. A PHASE file
can be one layer of a firmware — the driver that hands buffers to DMA
engines, drives registers and handles interrupts — compiled to C and built
with everything else. The complete guide is
[`docs/embedding.md`](https://github.com/CtxtArc/Phase/blob/main/docs/embedding.md);
[`examples/embedding/stm32f401`](https://github.com/CtxtArc/Phase/tree/main/examples/embedding/stm32f401)
is a working project built from ST's startup file and CMSIS header, with
its TIM2 driver in PHASE.

## 1. Write the driver without a `main`

```phase
import "devices/nucleo_f401re.phase";

event tick;

interrupt fn on_tim2() @ irq TIM2_IRQn {
    volatile_write(Tim2.SR, 0);
    signal tick;
}

fn ticker_start(hz: u32) {
    volatile_write(Rcc.APB1ENR.TIM2EN, 1);
    volatile_write(Tim2.PSC, 15999);
    volatile_write(Tim2.ARR, 1000 / hz - 1);
    volatile_write(Tim2.DIER.UIE, 1);
    volatile_write(Nvic.ISER[0], 1 << TIM2_IRQn);
    volatile_write(Tim2.CR1.CEN, 1);
}

fn ticker_wait() {
    wait tick;
}
```

## 2. Generate the C

```sh
phase emit-c --out-dir=build ticker.phase
# OK: wrote build/ticker.gen.h, build/ticker.gen.c, build/phase_runtime.h
```

`emit-c` checks the program like `phase check`, then writes three files and
nothing else — no `runtime/` directory needed. The header declares the
program's functions (`void ticker_start(uint32_t hz);`), so C can call them.

In a Makefile:

```make
build/ticker.gen.c build/ticker.gen.h: ticker.phase devices/nucleo_f401re.phase
	phase emit-c --out-dir=build ticker.phase
```

In CMake:

```cmake
add_custom_command(
  OUTPUT  ${CMAKE_BINARY_DIR}/ticker.gen.c ${CMAKE_BINARY_DIR}/ticker.gen.h
  COMMAND phase emit-c --out-dir=${CMAKE_BINARY_DIR} ${CMAKE_SOURCE_DIR}/ticker.phase
  DEPENDS ticker.phase)
target_sources(firmware PRIVATE ${CMAKE_BINARY_DIR}/ticker.gen.c)
target_include_directories(firmware PRIVATE ${CMAKE_BINARY_DIR})
```

## 3. Compile it with two defines

| Define | |
|---|---|
| `PHASE_TARGET_HW` | devices at their real addresses (without it, the C simulates them) |
| `PHASE_NO_SHORT_NAMES` | only `PHASE_`-prefixed names, so nothing collides with the vendor's header |

Everything the header defines is prefixed — `PHASE_DEV_Tim2`,
`PHASE_Stm32GpTimer_SR_UIF_Msk`, `phase_devtype_Stm32GpTimer_regs`,
`phase_event_tick` — and the short aliases (`Tim2`, …) exist only without
`PHASE_NO_SHORT_NAMES`.

## 4. Interrupt handlers land in the vendor's vector table

An IRQ given as a constant named the CMSIS way, `<Name>_IRQn`, is also
emitted as `<Name>_IRQHandler`. Vendor startup files define those as weak
symbols, so linking the generated C installs the handler:

```c
void TIM2_IRQHandler(void) {
    on_tim2();
}
```

Don't also define it in C — the link fails, which is the point. The board
files declare every IRQ under its CMSIS name.

## 5. Call it

```c
#include "stm32f4xx.h"
#include "ticker.gen.h"

int main(void) {
    ticker_start(10);
    for (int i = 0; i < 5; i++) {
        ticker_wait();
        /* … */
    }
}
```

The caller keeps the promises PHASE would have checked — buffers handed in
are the CPU's, and one a PHASE function gave to the hardware stays
untouched until PHASE hands it back. See [The C Boundary](The-C-Boundary).

## What to link

Depending on what the program uses:

- `sim_dma_wait`, `sim_device_wait` — needed by any program with a `sync`
  (it falls back to them for a buffer not handed over through an
  `address … until` register). Link `runtime/hw/phase_runtime_hw.c` with the
  board's `-DPHASE_BOARD_…` define, or write your own: return when the
  hardware is done with the buffer.
- `phase_addr_set`, `phase_addr_get` — behind `address_of`; inline in
  `phase_runtime.h` under `PHASE_TARGET_HW`.

A driver that only uses registers, interrupts and `wait`, like the
example's, needs neither.

`--checked` builds are for whole programs on the host; they don't cover C
calling into PHASE.
