Five minutes from an empty file to a program that runs, with its C side
written by you. It assumes `phase` is installed ([Installation](Installation)).

## 1. A project

PHASE links programs against a small C runtime and looks for it in a
`runtime/` directory above your file. The simplest project is a copy of
the repository's:

```sh
mkdir -p myproj/src && cd myproj
cp -r /path/to/Phase/runtime runtime
```

(Or work inside your clone of the repository, where `runtime/` already is.)

## 2. A program

`src/hello.phase`:

```phase
extern fn fill(dst: write buffer<f32, 8> @RAM);
extern fn print_mean(src: read buffer<f32, 8> @RAM);

fn main() {
    buffer<f32, 8> samples @RAM;
    fill(samples);
    move samples -> @DMA;      // a DMA engine owns the buffer now
    sync(samples);             // wait for it: the CPU owns it again
    print_mean(samples);
}
```

- `buffer<f32, 8> samples @RAM` — eight floats in ordinary memory, owned
  by the CPU. `@RAM` is the buffer's *domain*.
- `fill` and `print_mean` are `extern fn`s: you write them in C. `write`
  and `read` say what each does with the buffer it is given.
- `move samples -> @DMA` hands the buffer to a DMA engine; `sync` waits
  for the transfer and gives it back.

## 3. Check it

```console
$ phase check src/hello.phase
OK: src/hello.phase parsed and passed domain/ownership analysis (0 entities, 1 fn)
```

Now make the classic mistake — read the buffer before the transfer is
done — by swapping the last two lines:

```phase
    move samples -> @DMA;      // a DMA engine owns the buffer now
    print_mean(samples);       // reads it while the engine may still be writing
    sync(samples);
```

```console
$ phase check src/hello.phase
error: entity 'samples' is in domain @DMA but 'print_mean' expects @RAM for this argument
 --> src/hello.phase:8:16
  |
8 |     print_mean(samples);       // reads it while the engine may still be writing
  |                ^^^^^^^
note: 'samples' is moved to @DMA here
 --> src/hello.phase:7:5
  |
7 |     move samples -> @DMA;      // a DMA engine owns the buffer now
  |     ---------------------

src/hello.phase: 1 error found
```

The error says what is wrong; the note says where the buffer went to the
hardware. Put the lines back.

## 4. Run it without writing C

`--stub-externs` generates placeholder bodies that print each call:

```console
$ phase build --stub-externs --run src/hello.phase
OK: built /path/to/myproj/build/hello
[stub] fill(dst: 8 x f32)
[sim] sim_dma_wait("samples"): waiting for DMA transfer to complete (32 bytes)...
[sim] sim_dma_wait("samples"): DMA transfer complete
[stub] print_mean(src: 8 x f32)
```

A host build simulates the DMA engine: `sync` really waits on it.

## 5. Write the C side

PHASE wrote the prototypes into `build/hello.gen.h`: each buffer is a
pointer and its length, and a `read` buffer is `const`.

```c
void fill(float* dst, size_t dst_len);
void print_mean(const float* src, size_t src_len);
```

Implement them in `runtime/hello_extern.c` — the name is the program's
stem plus `_extern.c`:

```c
#include "hello.gen.h"
#include <stdio.h>

void fill(float *dst, size_t dst_len) {
    for (size_t i = 0; i < dst_len; i++) {
        dst[i] = (float)i;
    }
}

void print_mean(const float *src, size_t src_len) {
    float sum = 0;
    for (size_t i = 0; i < src_len; i++) {
        sum += src[i];
    }
    printf("mean = %.2f\n", sum / (float)src_len);
}
```

```console
$ phase build --run src/hello.phase
OK: built /path/to/myproj/build/hello
[sim] sim_dma_wait("samples"): waiting for DMA transfer to complete (32 bytes)...
[sim] sim_dma_wait("samples"): DMA transfer complete
mean = 3.50
```

The binary is `build/hello`; the C that PHASE generated is next to it in
`build/hello.gen.c`, readable.

## Next

- The [tutorial](https://github.com/CtxtArc/Phase/blob/main/docs/tutorial/README.md)
  goes from here to ping-pong DMA, circular buffers, protocols, registers
  and interrupts.
- [Writing Externs](Writing-Externs) covers the C side in full.
- [Targets](Targets) — the same program on a microcontroller.
