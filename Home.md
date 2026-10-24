<p align="center">
  <img src="images/phase-logo.png" alt="PHASE logo" width="160">
</p>

# PHASE wiki

**PHASE** (Physical Hardware Assurance & Safety Engine) is a compiler that
checks, before the code runs, who owns each buffer in a hardware pipeline —
the CPU, a DMA engine, a device — and whether every line of the program
respects that. You write the coordination in PHASE and the number crunching
in ordinary C; PHASE checks the hand-offs and lowers everything to plain,
readable C.

```phase
extern fn average(src: read buffer<f32, 256> @RAM) -> f32;

fn main() {
    buffer<f32, 256> samples @RAM;
    move samples -> @DMA;                  // the DMA engine owns it now
    let mean: f32 = average(samples);      // error: still owned by @DMA
    sync(samples);
}
```

```
error: entity 'samples' is in domain @DMA but 'average' expects @RAM for this argument
 --> too_early.phase:6:29
  |
6 |     let mean: f32 = average(samples);      // error: still owned by @DMA
  |                             ^^^^^^^
note: 'samples' is moved to @DMA here
 --> too_early.phase:5:5
  |
5 |     move samples -> @DMA;                  // the DMA engine owns it now
  |     ---------------------
```

## Current version: 3.0.0

- Runs on the host (simulated hardware), on QEMU's models of two ARM MPS2
  boards, and on ST NUCLEO boards. The **NUCLEO-F103RB** has run a PHASE
  program on silicon; the NUCLEO-F401RE target is built and tested on QEMU
  and still awaits a board. See [Targets](Targets).
- Checks DMA hand-offs, borrows, typestate protocols, hardware registers
  and interrupts — the full list is on [Concepts](Concepts).
- Lowers to C you can drop into an existing STM32 project
  ([Using PHASE in an existing project](Using-PHASE-in-an-Existing-Project)) and imports board files from a
  chip's CMSIS-SVD description ([Board files from SVD](Board-Files-from-SVD)).

## Where to start

| If you want to… | Read |
|---|---|
| Install it | [Installation](Installation) |
| Write and run a first program in five minutes | [Quick Start](Quick-Start) |
| Learn the language properly (15 minutes, every example compiles) | [PHASE in 15 minutes](https://github.com/CtxtArc/Phase/blob/main/docs/tutorial/README.md) |
| Look something up | [Language Reference](Language-Reference), [CLI Reference](CLI-Reference) |
| Drive registers and handle interrupts | [Registers and Interrupts](Registers-and-Interrupts) |
| Run on a board | [Targets](Targets), [Running on a NUCLEO](Running-on-a-NUCLEO) |
| Write the C side | [Writing Externs](Writing-Externs), [The C Boundary](The-C-Boundary) |
| Understand an error | [Troubleshooting](Troubleshooting) |
| See what it catches | [Bug Gallery](Bug-Gallery) |
| Know what it doesn't do | [Limitations](Limitations) |
| Work on the compiler | [Architecture](Architecture) |

The repository's [README](https://github.com/CtxtArc/Phase#readme) and
[specification](https://github.com/CtxtArc/Phase/blob/main/phase_specification.md)
are the authoritative references; these pages are the guided way in.
