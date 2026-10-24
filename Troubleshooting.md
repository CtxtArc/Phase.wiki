The messages you're most likely to meet, what they mean, and the usual
fix. Every compile error comes with notes pointing at the line that caused
it — read those first. For each rule's precise statement, see the
[specification](https://github.com/CtxtArc/Phase/blob/main/phase_specification.md).

## Compile errors

**`entity 'x' is in domain @DMA but 'f' expects @RAM for this argument`**
The hardware still owns `x` — the note shows where it was handed over.
`sync(x);` (or `wait E for x;`, or a helper declared `@DMA -> @RAM`) before
using it.

**`entity 'x' is still owned by @DMA when 'main' returns`** (or `when its
block ends`)
A transfer would outlive the memory it writes into. Take the buffer back
before the function returns or the block ends.

**`parameter 'b' must be in @RAM when 'f' returns (its signature says @DMA -> @RAM), but it is in @DMA`**
The function's body doesn't keep its signature's promise. Add the `sync`,
or change the signature.

**``entity 'x' is @RAM at the end of the `while` body but @DMA when the loop is entered``**
A loop body must leave every buffer as it found it. In a streaming loop,
trade the buffers' roles at the end of each iteration with `swap a, b;` or
`rotate a, b, c;`.

**`entity 'x' disagrees on domain across incoming branches (@DMA vs @RAM)`**
After `if`/`else`, both paths must leave `x` in the same domain — including
an `if` without an `else`.

**`'f' may write its parameter 'x', but 'v' is read-only`**
**`'f' doesn't declare whether it writes its parameter 'x', but 'v' is read-only`**
Read-only data (a read borrow, a `read` parameter) can go only to `read`
parameters. If `f` really only reads, mark its parameter `read`.

**`entity 'd' is borrowed by 'v'; it cannot be used directly until that borrow is released`**
`release v;` first.

**`expected state Checked, found Parsed`**
**`'p' is declared as Packet<Checked> but 'parse' returns Packet<Parsed>`**
A protocol step was skipped. Call the function that produces the state;
annotations can't create one.

**`value 'p' was already consumed (passed to 'decode')`**
A typestate value is used once. Use what `decode` returned.

**`writing field 'D.R.F' reads 'D.R', changes the field and writes it back -- and interrupt handler 'h' (IRQ n) also writes 'D.R' …`**
Put the write in `critical { … }`, or write the whole register.

**``writing field 'D.R.F' writes back a 1 to every set bit of `w1c` field 'G' …``**
Writing one field would clear other pending flags. Write the whole
register: `volatile_write(D.R, 1 << bit);`.

**`16 does not fit in 'Timer.CTRL.PRESCALE' (4 bits, at most 15)`**
Literals and constants are checked against the field's width.

**`'D.R' is read-only; it cannot be written`** / **`… is write-only; it cannot be read`**
As declared in the register map — check the reference manual, then the
board file.

**`` `wait e` never returns: nothing signals 'e' ``**
No interrupt handler (or function a handler calls) contains `signal e;`.

**`` `wait e` in interrupt handler code would never return ``**
Handlers can't wait. Signal an event instead, and wait for it in `main`.

**`codegen does not yet support this expression form: …`**
The program is correct but uses a form the C generator doesn't handle yet.
The usual two: `return` with an expression (write `let y: u32 = …; return
y;`) and a call inside an `if`/`while` condition (call first, into a `let`,
then test it). See [Language Reference](Language-Reference).

## Build problems

**`this program declares 1 extern fn(s) but '…/runtime/<stem>_extern.c' was not found`**
Write that file ([Writing Externs](Writing-Externs)), or build with
`--stub-externs` to try the program first.

**``could not find a PHASE `runtime/` directory (containing phase_runtime.h) …``**
Work inside a directory that has the repository's `runtime/` above it, or
`export PHASE_RUNTIME_DIR=/path/to/Phase/runtime`.

**`could not invoke 'arm-none-eabi-gcc' …`**
Install the ARM toolchain ([Installation](Installation)), or set `PHASE_ARM_CC`.

**`--checked and --stub-externs need a host build …`**
Both print through libc, which a board build doesn't have. Drop `--target`.

## At run time (host builds)

**`` PHASE: `sync(x)` never returns: Dma.CR[0].EN == 0 never holds (this host build ran the simulated hardware 1000 times) ``**
`x` went to a register declared `address … until`, and nothing on the host
plays the device. Define `phase_sim_hardware()` in your extern file to
complete the transfer ([Writing Externs](Writing-Externs)).

**`` PHASE: `wait e` never returns: no interrupt handler signals it (this host build ran every handler 1000 times) ``**
The handlers ran, but none raised `e` — usually because they test a status
flag only the hardware sets. Set it from `phase_sim_hardware()`.

**`PHASE runtime check failed: …`** (exit status 70, `--checked` builds)
The runtime checker caught an ownership violation. If `phase check`
accepted the program, that's an analyzer bug — please report it with the
program.

## On a NUCLEO

See [Running on a NUCLEO](Running-on-a-NUCLEO): serial-port permissions,
leftover output from an older program, and a board that isn't the one you
named.
