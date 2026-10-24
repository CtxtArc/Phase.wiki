ST's NUCLEO-64 boards need only their USB cable: the on-board ST-LINK
flashes the chip and presents its console (USART2) as a USB serial port.
PHASE supports the **NUCLEO-F103RB** (run on silicon) and the
**NUCLEO-F401RE** (built and QEMU-tested, awaiting a board). The full notes
are in [`docs/nucleo.md`](https://github.com/CtxtArc/Phase/blob/main/docs/nucleo.md).

## Setup

You need `arm-none-eabi-gcc` with newlib, one of `probe-rs`, `openocd` or
`st-flash`, and access to the serial port — see [Installation](Installation). On Arch:

```sh
sudo pacman -S arm-none-eabi-gcc arm-none-eabi-newlib openocd stlink
sudo usermod -aG uucp $USER     # for /dev/ttyACM0; log in again afterwards
```

## Build, flash, watch

```sh
phase build --target=nucleo-f103rb --run examples/nucleo_f103rb_blink.phase
```

```
OK: built …/build/nucleo_f103rb_blink.elf and …/build/nucleo_f103rb_blink.bin for nucleo-f103rb
flashing with probe-rs
flashing with probe-rs reset
tick 1
tick 2
…
tick 16

[phase] main returned
```

with LD2, the green LED, blinking. `--run`:

1. writes `.elf` and `.bin`;
2. opens the serial port (it listens before flashing, so nothing is missed);
3. flashes with the first of `probe-rs` (connecting under reset), `openocd`,
   `st-flash` on your `PATH`;
4. prints the console until `[phase] main returned`, or gives up after 30
   seconds.

| Variable | |
|---|---|
| `PHASE_SERIAL` | the serial port, if it isn't found (`/dev/serial/by-id/*STLink*`, then `/dev/ttyACM0`) |
| `PHASE_RUN_TIMEOUT` | seconds to wait for `main` to return (default 30) |
| `PHASE_ARM_CC`, `PHASE_ARM_OBJCOPY` | the cross compiler and objcopy, if not `arm-none-eabi-gcc` / `-objcopy` |

### Without `--run`

`phase build --target=nucleo-f401re examples/nucleo_blink.phase`, then any of:

- copy `build/nucleo_blink.bin` to the board's USB drive;
- `probe-rs download --chip STM32F401RETx --connect-under-reset build/nucleo_blink.elf`,
  then `probe-rs reset --chip STM32F401RETx --connect-under-reset`;
- `openocd -f interface/stlink.cfg -f target/stm32f4x.cfg -c "program build/nucleo_blink.elf verify reset exit"`;

and watch the console with `picocom -b 115200 /dev/ttyACM0`. The black
reset button (B2) runs the program again.

## The programs

| Board | Program | Expect |
|---|---|---|
| F103RB | `examples/nucleo_f103rb_blink.phase` | `tick 1` … `tick 16`, LD2 blinking — **verified on a board** |
| F401RE | `examples/nucleo_blink.phase` | `tick 1` … `tick 16`, LD2 blinking |
| F401RE | `examples/nucleo_dma_copy.phase` | `block 0 in lo: ok` … `block 7 in hi: ok`, then `ring: blocks 8 and 9` |
| F401RE | `examples/nucleo_adc_dma.phase` | five lines like `round 1: VREFINT 1497 (1490..1503), factory value 1500, supply 3306 mV: ok` |
| F401RE | `examples/embedding/stm32f401` (`make`) | `tick`/`tock` five times, then `done` |

`nucleo_adc_dma` is an ADC-to-memory DMA driver written in PHASE down to the
hand-off: ADC1 measures the chip's internal reference voltage, DMA2 stream 0
moves 64 samples at a time into a buffer, and `sync` takes it back once the
stream clears its own enable bit. The C side compares the readings with ST's
factory calibration and prints the supply voltage.

## What the board runs on

The internal oscillator the chip starts on, with no PLL: 8 MHz on the
F103RB, 16 MHz on the F401RE, every bus at that speed. The runtime sets up
USART2 before `main` and prints `[phase] main returned` after it; then, with
a debugger attached, it stops with a semihosting exit, and otherwise the
core sleeps.

## When something's off

- **`Permission denied` on `/dev/ttyACM0`** — your user isn't in `uucp`
  (Arch) or `dialout` (Debian/Ubuntu) yet, or you haven't logged in again.
- **Lines from an older program before `tick 1`** — the board was still
  running what it had before; they come from the serial port's buffer.
- **The debugger reports a Cortex-M3 when you built for the F401RE** (or the
  other way round) — the board isn't the one you named; build for the one in
  front of you.
- **Nothing after flashing** — check the port with `PHASE_SERIAL`, press B2,
  and raise `PHASE_RUN_TIMEOUT` for longer programs.

Results from a board you've run — especially the F401RE's DMA and ADC
programs — are welcome as issues.
