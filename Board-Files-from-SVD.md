Every Cortex-M vendor describes its chips' registers in a CMSIS-SVD file
(an XML file per chip, found in the vendor's device pack and collected in
[cmsis-svd-data](https://github.com/cmsis-svd/cmsis-svd-data)).
`phase import-svd` turns one into a PHASE board file, so the register map
your program is checked against is the vendor's, not one typed by hand.
Full notes: [`docs/svd_import.md`](https://github.com/CtxtArc/Phase/blob/main/docs/svd_import.md).

```sh
phase import-svd STM32F401.svd > stm32f401.phase                  # every peripheral
phase import-svd --only=RCC,GPIOA,USART2,DMA2,ADC1 STM32F401.svd > board.phase
```

The board file goes to stdout; notes about anything left out go to stderr,
ending with a count:

```
note: TIM2.CCMR1_Input: at the same offset as 'CCMR1_Output' (an alternate view of it); left out
OK: imported 54 devices (391 register declarations) from STM32F401.svd
```

## What it keeps

- Peripherals as `device`s at their base addresses, with each register's
  offset, size, access, reset value and fields.
- Peripherals that share a layout (`derivedFrom`) as a `device type` and
  its instances, when two or more of them are imported.
- SVD arrays and clusters as register arrays. Registers a vendor wrote out
  one by one — `S0NDTR` … `S7NDTR`, evenly spaced and alike — become
  one array, `SxNDTR[8]`.
- `oneToClear`, `zeroToClear` and read-`clear` fields as `w1c`, `rc_w0` and
  `rc`.
- Every interrupt, as `const NAME_IRQn: u32 = N;` under CMSIS's names.

## What you add by hand

- **Which registers hold DMA addresses** — mark them `address`, with
  `until REG.FIELD == N` for when the device is done. A field that spans the
  whole register is dropped on import, so the register is ready for it.
- **Which flags clear on write**, if the vendor left that out of the SVD
  (ST does): mark them `w1c` or `rc_w0` from the reference manual, so PHASE
  catches field writes that would clear them.

## Checked against ST's own files

ST's whole `STM32F401.svd` imports into a file `phase check` accepts, and
all 212 registers of the hand-written `nucleo_f401re.phase` board file —
itself checked against ST's CMSIS header — are at the same addresses in the
import, with all 662 fields they share by name in the same bits.
