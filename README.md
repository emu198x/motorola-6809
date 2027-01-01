# motorola-6809

The Motorola MC6809 CPU, stepped by E/Q clock phase with a pin-level bus
interface, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-motorola-6809`](https://github.com/emu198x/motorola-6809/tree/main/crates/emu198x-motorola-6809) | [crates.io](https://crates.io/crates/emu198x-motorola-6809) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Dragon 32 and 64 use it. The Tandy Color
Computer is the other machine the crate is written for.

## What it models

- **Instructions:** the documented opcode pages, including the `$10` and
  `$11` prefixes, indexed addressing, stack operations, and interrupt
  handling for IRQ, FIRQ, NMI, SWI, SYNC and CWAI.
- **Bus cycles:** `tick` advances one bus cycle, and `tick_phase` advances
  one E/Q phase. Q leads E; the CPU samples interrupts on falling Q and
  consumes read data on falling E.
- **Pins:** address, data, R/W, BA, BS, LIC, `AVMA`, BUSY, HALT and TSC,
  read through `pins()`.
- **Undocumented behaviour:** every undocumented opcode on all three pages
  except two, and every undocumented indexed postbyte except eight, which
  [still halt](#not-modelled). That includes the aliases, XNC, XDEC and XCLR,
  HCF's test mode, the interrupts at `3E`, the store immediates and repeated
  prefixes. Mixed-width `TFR` and `EXG`, the discarded reads of register
  instructions and DAA's overflow flag follow real hardware too.

The CPU owns no bus. The caller supplies memory between ticks and reads the
pins. State is public and serialisable so machine snapshots can use it.

It models one MC6809 and makes no distinction between manufacturers or
silicon revisions. The timing tables come from Motorola's MC6809E
documentation. The hardware observations are from a Dragon and a CoCo 2B,
and the repository's notes say they are not a survey of manufacturers or
revisions. I have not checked whether any revision behaves differently.

## Using it

```rust
use emu198x_motorola_6809::Mc6809;

let mut cpu = Mc6809::new();
let mut memory = [0u8; 0x10000];
// LDA #$42 at $4000.
memory[0x4000] = 0x86;
memory[0x4001] = 0x42;
cpu.regs.pc = 0x4000;
cpu.addr = 0x4000;
cpu.sync = true;
// Each tick: the caller serves the bus, then the CPU takes a cycle.
for _ in 0..2 {
    if cpu.rw {
        cpu.data_in = memory[cpu.addr as usize];
    } else {
        memory[cpu.addr as usize] = cpu.data;
    }
    cpu.tick();
}
let a = cpu.regs.a;
```

The [API documentation](https://docs.rs/emu198x-motorola-6809) is on docs.rs.

## How it is checked

The tests are in
[`src/lib.rs`](https://github.com/emu198x/motorola-6809/blob/main/crates/emu198x-motorola-6809/src/lib.rs),
with fixtures in
[`tests/data/`](https://github.com/emu198x/motorola-6809/tree/main/crates/emu198x-motorola-6809/tests/data).
XRoar is an emulator. Comparing with it is comparing with an implementation,
not a measurement of hardware. The notes in `tests/data/README.md` say so for
each fixture.

| Area | Checked against |
|---|---|
| Official opcode timing and instruction bytes | Motorola's MC6809E opcode timing tables. A source comment says the fixtures are small and are expanded as the matrix is transcribed |
| Mixed-width `TFR` and `EXG`, 800 cases | XRoar's `EXG`/`TFR` code; the observations in Ciaran Anscomb's Dragon article and Tim Lindner's CoCo 2B experiment |
| Five inherent opcode aliases, 480 bus traces | XRoar's full CPU core; David Banks's hardware-validated record of undocumented 6809 behaviour |
| Six memory opcode aliases and the documented forms they copy, 112 bus traces | XRoar's full CPU core; David Banks's record |
| Other undocumented opcodes and indexed postbytes, 288 bus traces | David Banks's record; David Flamand's "The Comprehensive Document of 6809 Undocumented and Undefined Behavior" (2022), which he determined by experiment; XRoar's full CPU core, with the exceptions below |
| Prefixes, HCF, and the flags of the store immediates | David Banks's record and David Flamand's document. XRoar does not model these in full |
| Discarded reads of 32 register instructions, 3,072 traces | XRoar's full CPU core |
| DAA result and flags, 65,536 cases | XRoar's full CPU core, and the published hardware rule for the overflow flag |
| Accumulator operations XNC, XDEC and XCLR | XRoar's full CPU core, except XDEC's carry, which follows the published hardware rule, MAME and 6809Decoder |
| Bus cycles of every documented memory, `LEA`, `JMP` and `JSR` instruction, in every documented addressing mode | XRoar's full CPU core; Motorola's MC6809E data sheet (1984), figure 17; nine instructions from logic-analyser captures of a real 6809, published with David Banks's 6809Decoder |
| Bus cycles of `SWI`, `SWI2` and `SWI3` | XRoar's full CPU core; for `SWI2`, the same captures of a real 6809 |
| Interrupt sampling, HALT, TSC, SYNC, CWAI, other instruction behaviour | No source named in the tests |

One test compares bus cycles with a trace captured from a real 6809, in a
Positron 9000. The notes record that I made no new physical measurement.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Amotorola-6809),
where this chip's issues carry the `chip:motorola-6809` label. This list was
last checked against it on 1 January 2027.

- **Stack, call and return cycles are in the wrong
  order.** `PSHS`, `PULS`, `PSHU`, `PULU`, `BSR`, `LBSR`, `RTS`, `RTI` and
  `CWAI` take the right number of cycles and leave the right registers, but
  their discarded reads and idle cycles are misplaced.
  `TSTA` and `TSTB` idle where the processor reads the next program byte.
  ([emu198x#130](https://github.com/emu198x/emu198x/issues/130))

## Uncertainties

These are places where I don't know that the crate is right.

- **The reference is not hardware.** Most fixtures come from XRoar. The
  issue says XRoar has limits of its own, including HCF bus activity, so
  agreement with it is not proof of hardware behaviour.
  ([emu198x#130](https://github.com/emu198x/emu198x/issues/130))
- **Discarded reads in three indexed modes.** With a 16-bit offset, `D,R` and
  `[address]`, Motorola's data sheet shows a read of a program byte where
  XRoar shows an idle cycle. The crate follows Motorola. The captures agree
  with Motorola for the first two, and hold no example of the third.
- **`TSTA` and `TSTB` timing.** Motorola's opcode map gives two cycles.
  XRoar gives three, with an extra read at `$FFFF`. The crate follows
  Motorola, and the notes say MAME and 6809Decoder corroborate it. The
  XRoar rows are excluded from the register-read fixture.
- **Where XRoar differs from the hardware records.** The crate follows the
  records, and each has a test. XRoar sets `XDEC`'s carry the other way round,
  takes one cycle fewer for postbytes `xE`, stores X and U instead of Y and S
  for `10 8F` and `10 CF`, does nothing for some prefixed opcodes, and does not
  count through memory after HCF.
- **Flags after `3E`.** Banks says it leaves F and I alone. Flamand says it
  sets them. The crate follows Banks, whose record notes the point explicitly.
- **Idle cycles in the undocumented postbytes.** The records give the address
  and the number of cycles. The order of the discarded accesses comes from
  XRoar, and for the extended postbyte `8F` from Motorola's `[address]` mode.
- **Mixed-width `TFR` and `EXG` on real hardware.** The behaviour comes
  from two published observations, one on a Dragon and one on a CoCo 2B.
  The notes say these are not a survey of manufacturers or revisions, and
  that undefined register selectors are outside the fixture.
- **What the transfer reference checks.** The XRoar wrapper checks values
  and write order only. It does not validate bus timing or NMI arming.

## Not modelled

These halt the CPU as a diagnostic, in place of what real hardware does.
The evidence does not settle them, and a guess would hide the gap.
([emu198x#130](https://github.com/emu198x/emu198x/issues/130))

- **`10 8D` and `11 8D`.** Flamand describes `10 8D` as an `LBRA` whose result
  depends on the opcode it lands on, and is sometimes unpredictable. Banks's
  general rule makes both a `BSR`. XRoar treats both as `LBRA`.
- **Postbytes `8A`, `9A`, `AA`, `BA`, `CA`, `DA`, `EA` and `FA`.** Flamand
  gives the address, the change to A and the cycle count, but not which cycle
  holds the extra read he describes. XRoar uses a different address.

One other gap does not halt. `TFR` and `EXG` leave the destination alone when
the source is an undefined register. Flamand measured `$FF` or `$FFFF`.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and the CPU's manufacturer and
revision, include the instruction sequence, and say what real hardware does
and how you know: a datasheet page, a published trace, or a test program.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/motorola-6809/blob/main/crates/emu198x-motorola-6809/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
