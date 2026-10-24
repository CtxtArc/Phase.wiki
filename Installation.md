PHASE is built from source with Cargo. What else you need depends on where
your programs will run.

| You want to… | You need |
|---|---|
| Check programs, build and run them on your computer | Rust (stable) and a C compiler (`cc`) |
| Build for the ARM boards | + `arm-none-eabi-gcc` with newlib |
| Run on QEMU's models of the MPS2 boards | + `qemu-system-arm` |
| Flash a NUCLEO board with `--run` | + one of `probe-rs`, `openocd`, `st-flash`, and access to its serial port |

## 1. Build the compiler

```sh
git clone https://github.com/CtxtArc/Phase.git
cd Phase
cargo install --path crates/driver     # puts `phase` on your PATH
phase --version                        # phase 3.0.0
```

Without installing, `cargo build --release` leaves the binary at
`target/release/phase`, and `cargo run --release --bin phase -- <args>`
runs it.

## 2. The runtime directory

`phase build` links your program against the C files in the repository's
`runtime/` directory. It finds them by walking up from your `.phase` file
to the nearest directory that contains `runtime/`, then from the current
directory. Working inside your clone, there is nothing to set up. For a
program elsewhere:

```sh
export PHASE_RUNTIME_DIR=/path/to/Phase/runtime
```

The generated C and the binary go into `build/` next to that `runtime/`.
`phase check` and `phase emit-c` need no runtime at all.

## 3. ARM toolchain and QEMU (optional)

Debian / Ubuntu:

```sh
sudo apt-get install --no-install-recommends gcc-arm-none-eabi libnewlib-arm-none-eabi qemu-system-arm
```

Arch Linux:

```sh
sudo pacman -S arm-none-eabi-gcc arm-none-eabi-newlib qemu-system-arm
```

Check it:

```sh
phase build --target=mps2-an385 --run examples/uart_hello.phase
# OK: built .../build/uart_hello.elf for mps2-an385; running it on qemu-system-arm
# Hello from PHASE
```

`PHASE_ARM_CC` and `PHASE_QEMU` point `phase` at a compiler or QEMU that
isn't on your `PATH` under its usual name.

## 4. Flashing tools for NUCLEO boards (optional)

`phase build --target=nucleo-… --run` uses the first of these it finds:

- **probe-rs**: `cargo install probe-rs-tools`, plus its udev rules
- **OpenOCD**: `sudo pacman -S openocd` / `sudo apt-get install openocd`
- **st-flash**: `sudo pacman -S stlink` / `sudo apt-get install stlink-tools`

None of them? Copy the `.bin` that `phase build` writes to the board's USB
drive instead.

The console is the ST-LINK's USB serial port (`/dev/ttyACM0` on Linux).
Your user needs access to it: the `uucp` group on Arch, `dialout` on
Debian and Ubuntu.

```sh
sudo usermod -aG uucp $USER      # Arch; log out and in again
```

## 5. Editor support (optional)

Highlighting and live errors in VS Code, Neovim, Vim, Helix and Emacs: see
[Editor Support](Editor-Support).

## Running the test suite

```sh
cargo test --workspace
```

The tests that need the ARM toolchain and QEMU skip themselves, with a
message, when those are missing; set `PHASE_REQUIRE_HW_TOOLS=1` to make
that a failure instead (CI does).
