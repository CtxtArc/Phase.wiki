`phase build --target=NAME` picks where a program runs. The PHASE source
doesn't change between targets; the board file it imports, and the C behind
its externs, do.

| `--target=` | Runs on | CPU | `--run` | Status |
|---|---|---|---|---|
| `host` (default) | your computer, hardware simulated | — | runs the binary | every example |
| `mps2-an385` | ARM MPS2 AN385, on QEMU | Cortex-M3 | `qemu-system-arm -M mps2-an385` | tested on QEMU |
| `mps2-an505` | ARM MPS2 AN505, on QEMU (PL081 DMA) | Cortex-M33 | `qemu-system-arm -M mps2-an505` | tested on QEMU |
| `nucleo-f103rb` | ST NUCLEO-F103RB | Cortex-M3 | flashes the board, shows its console | **run on silicon** |
| `nucleo-f401re` | ST NUCLEO-F401RE (DMA2, ADC1) | Cortex-M4 | flashes the board, shows its console | tested on QEMU; awaiting a board |

## Host

`cc` compiles the generated C with `runtime/phase_runtime.c`. Devices are
simulated register blocks starting from their declared reset values, `sync`
waits on a simulated transfer engine, and a `wait` runs every interrupt
handler once (there is nothing to interrupt). `--checked` and
`--stub-externs` work only here.

## The MPS2 boards (QEMU)

Builds `build/<stem>.elf` with `arm-none-eabi-gcc` and the bare-metal
runtime in `runtime/hw/` (startup and vector table, linker script, the
waits behind `sync`). `--run` starts QEMU with semihosting, so the program
exits cleanly when `main` returns.

```sh
phase build --target=mps2-an385 --run examples/uart_hello.phase     # Hello from PHASE
phase build --target=mps2-an385 --run examples/timer_ticks.phase    # five timer interrupts
phase build --target=mps2-an505 --run examples/dma_stream.phase     # ten PL081 DMA transfers
phase build --target=mps2-an505 --run examples/dma_sync.phase       # sync on the channel's own bit
```

The AN505 runs in the Secure state: its peripherals are used at their
Secure addresses (Non-secure + `0x10000000`), as its board file declares.

## The NUCLEO boards

Builds `build/<stem>.elf` and `build/<stem>.bin`. `--run` flashes the board
through its ST-LINK and prints its serial console until `main` returns.
Before `main`, the runtime sets up the console (USART2 on PA2/PA3, 115200
baud) on the chip's internal oscillator; after it, it prints
`[phase] main returned` and stops. Details: [Running on a NUCLEO](Running-on-a-NUCLEO).

| | NUCLEO-F103RB | NUCLEO-F401RE |
|---|---|---|
| Chip | STM32F103RB, 128 KB flash, 20 KB RAM | STM32F401RE, 512 KB flash, 96 KB RAM |
| Clock | 8 MHz HSI | 16 MHz HSI |
| Board file | `examples/devices/nucleo_f103rb.phase` — RCC, GPIO (CRL/CRH), USART1–3, TIM2–4, NVIC | `examples/devices/nucleo_f401re.phase` — RCC, GPIO, USARTs, DMA1/DMA2, ADC1, TIM2–5, NVIC |
| Checked against ST's CMSIS header | not yet | yes: every register, field and IRQ |
| Programs | `nucleo_f103rb_blink.phase` (ran on the board) | `nucleo_blink.phase`, `nucleo_dma_copy.phase`, `nucleo_adc_dma.phase` |
| DMA | not yet (DMA1 has channels, not streams) | DMA2 streams, `address … until CR.EN == 0` |
| probe-rs chip / OpenOCD target | `STM32F103RBTx` / `target/stm32f1x.cfg` | `STM32F401RETx` / `target/stm32f4x.cfg` |

Name the board in front of you: `phase` builds for the target you give it,
and an F401RE program won't run on an F103RB.

## Your own project's build

`phase emit-c` writes the C for any Cortex-M project — a vendor IDE, a
Makefile, CMake — without a `--target`. See
[Using PHASE in an existing project](Using-PHASE-in-an-Existing-Project).

## Another board

A new target is an entry in the driver's board table
(`crates/driver/src/main.rs`) plus its linker script and board header in
`runtime/hw/`, and a board file of its devices (which
[SVD import](Board-Files-from-SVD) can start). What real boards still need
from the language is listed in
[`docs/real_boards.md`](https://github.com/CtxtArc/Phase/blob/main/docs/real_boards.md).
