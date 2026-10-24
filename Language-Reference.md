The whole language on one page, as a lookup. Every construct here appears
in a program that passes `phase check`; the full rules are in the
[specification](https://github.com/CtxtArc/Phase/blob/main/phase_specification.md),
Part 3. For a guided introduction, read the
[tutorial](https://github.com/CtxtArc/Phase/blob/main/docs/tutorial/README.md).

## Lexical

- Comments: `// line` and `/* block */`.
- Integers: `42`, hex `0x40004000`. Floats: `1.5`. Booleans: `true`,
  `false`.
- Identifiers: letters, digits, `_`. Keywords are lowercase: `fn`, `extern`,
  `let`, `buffer`, `entity`, `state`, `move`, `sync`, `borrow`, `release`,
  `destroy`, `swap`, `rotate`, `split`, `join`, `into`, `read`, `write`,
  `if`, `else`, `while`, `return`, `true`, `false`. Some words are keywords
  only where an item or statement starts with them: `device`, `type`,
  `const`, `import`, `event`, `interrupt`, `signal`, `wait`, `for`,
  `critical`.

## Types

| Type | Meaning | In C |
|---|---|---|
| `u8` `u16` `u32` `u64` `i8` `i16` `i32` `i64` | integers | `uint8_t` … `int64_t` |
| `f32` `f64` | floats | `float`, `double` |
| `bool` | | `bool` |
| `buffer<T, N>` | `N` elements of `T`, in a domain | a pointer and a `_len` |
| `buffer<T, _>` | any length — **parameters only** | the same; the callee is told the length |
| `Name` | an `entity` | a struct |
| `Name<State>` | an entity in a typestate | a struct |

## Domains

`@RAM`, `@STACK` (the CPU's), `@DMA`, `@DEVICE` (the hardware's: `sync`
before use), `@MMIO` (a register). See [Concepts](Concepts).

## Items

```phase
import "devices/nucleo_f401re.phase";        // every item of that file

const BLOCK: u32 = 64;                       // computed at compile time
const MASK: u32 = 1 << 4 | 1 << 0;

entity Packet : @RAM {
    len: u32,
    crc: u32
}

state Packet {
    Received -> Decoded -> Validated
}

extern fn fill(dst: write buffer<f32, 64> @RAM);                  // you write it in C
extern fn start_capture(dst: write buffer<f32, 64> @RAM -> @DMA); // hands it to the hardware
extern fn process(x: read buffer<f32, _> @RAM);                   // any length
extern fn receive() -> Packet<Received>;
extern fn handle(p: read Packet<Validated>);

fn wait_capture(b: buffer<f32, 64> @DMA -> @RAM) {               // a PHASE function
    sync(b);
}

event tick;

interrupt fn on_timer() @ irq 28 { signal tick; }                 // or @ irq TIM2_IRQn
```

Devices and register maps are on
[Registers and Interrupts](Registers-and-Interrupts).

### Parameters

```
[read | write] NAME: TYPE [@DOMAIN [-> @DOMAIN]]
```

- `read`: the function only reads (a `const` pointer in C; not consumed if
  it's a typestate value). `write`: it may write. Neither: assumed to write.
- `@A -> @B`: the argument arrives in `@A` and the function hands it back
  in `@B` — the signature of "start a transfer" (`@RAM -> @DMA`) or "wait
  for one" (`@DMA -> @RAM`). `read` can't be combined with a change.

## Statements

| Statement | Effect |
|---|---|
| `buffer<f32, 64> a @RAM;` | declare a buffer in a domain |
| `let n: u32 = 0;` | a scalar local |
| `let p: Packet<Received> = receive();` | a typestate value from a call |
| `n = n + 1;` | reassign a scalar local |
| `move a -> @DMA;` | hand `a` to the hardware |
| `sync(a);` | wait for the hardware, take `a` back |
| `let v = borrow a read;` / `… write;` | a temporary view |
| `release v;` | end the view |
| `destroy a;` | free it; nothing may use it after |
| `swap a, b;` | exchange two buffers' storage (ping-pong) |
| `rotate a, b, c;` | each name takes the next one's storage (rings) |
| `split ring into lo, hi;` | equal slices, each tracked on its own |
| `join lo, hi into ring;` | whole again |
| `if c { … } else { … }` | both paths must agree on every buffer's domain |
| `while c { … }` | the body must leave every buffer as it found it |
| `return;` / `return x;` | `x` must be a plain name |
| `f(a, b);` | a call, checked against the signature |
| `signal tick;` | raise an event (usually from a handler) |
| `wait tick;` | sleep until it is raised, then clear it |
| `wait done for a, b;` | …and take back the buffers its interrupt handed back |
| `critical { … }` | run with interrupts off |
| `volatile_write(Dev.REG.FIELD, v);` | write a register or field |
| `let x: u32 = volatile_read(Dev.REG);` | read one |

## Expressions

Conditions and right-hand sides take names, literals, constants,
comparisons, arithmetic, bit operations and a `volatile_read`:

| Precedence (loosest first) | Operators |
|---|---|
| comparison | `==` `!=` `<` `<=` `>` `>=` |
| bit or | `\|` |
| bit xor | `^` |
| bit and | `&` |
| shift | `<<` `>>` |
| additive | `+` `-` |
| multiplicative | `*` `/` |
| unary | `~` |

As in Rust, not C: `x & MASK == 0` means `(x & MASK) == 0`. Bit operations
work on the unsigned 64-bit pattern, and a shift by 64 or more is 0.

Not in the language: `&&`, `||`, `!`, unary `-`, `%`, and calls inside an
`if`/`while` condition — call first, then test the result:

```phase
let go: bool = ready();
if go {
    …
}
```

Calls go in statements and in `let` initializers. A `return` takes a plain
name (`let y: u32 = x * 2; return y;`).

## Constants

`const NAME: u32 = expr;` — `u8`, `u16`, `u32` or `u64`, computed when the
program is compiled from literals, other constants and the operators above.
A negative, overflowing or too-wide value is an error, and so is a division
by zero. A constant written to a register is checked against the field like
a literal.

## Builtins

| Builtin | |
|---|---|
| `volatile_read(R)` / `volatile_write(R, v)` | `R` is `Dev.REG`, `Dev.REG.FIELD`, `Dev.REG[i]` or `Dev.REG[i].FIELD` (`i` a constant) |
| `address_of(buf)` | written to an `address` register: hands `buf` to the hardware |
| `address_of(Dev.REG)` | a register's bus address, for a DMA source or destination; nothing changes hands |
| `NAME @MMIO` | the pre-2.0 form of a register: a simulated `uint32_t` (`volatile_read(STATUS @MMIO)`) |
