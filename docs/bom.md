# Bill of materials and tools

## Status

Preliminary list. Validate the electrical schematic, minimum supply voltage, power consumption and available space before ordering. Prices and suppliers are not verified.

## Electronic components

| Component | Quantity | Purpose | Status |
| --- | ---: | --- | --- |
| ATtiny85V-10PU | 3 | Low-power controller | Candidate |
| RV-3028-C7 breakout | 1 | Real-time clock | Candidate |
| AO3400A and SOT-23 adapter | 3 | LED switching | Candidate; verify at minimum gate voltage |
| CR2032 cell | 2 | Controller supply | To order after validation |
| CR2032 holder | 2 | Cell mounting | Candidate |
| AAA cells | 2 | LED supply | Existing supply; replacement if needed |
| Five-LED board | 1 | Decorative lighting | Existing; reuse |
| Miniature push button | 2 | Manual control | Candidate |
| Resistors: 1 kΩ, 10 kΩ, 100 kΩ | 5 each | Bias and control | Values TBD |
| 100 nF capacitors | 5 | Decoupling | Candidate |
| DIP-8 socket | 2 | Controller mounting | Candidate |

Quantities include prototype spares. Supplier, purchase link, unit price and actual purchase status are TBD for all new items.

## Prototyping and assembly

| Item | Quantity | Status |
| --- | --- | --- |
| Breadboard and jumper wires | 1 set | Check availability |
| Perforated prototype board | 1 | Check availability |
| Thin flexible wire | 1 set | Check availability |
| Miniature connectors | 1 set | Check availability |
| Heat-shrink tubing | 1 set | Check availability |
| AVR ISP programmer (USBasp candidate) and adapter | 1 | Verify macOS and 3 V target compatibility |

## Tool inventory

- [x] Digital multimeter
- [x] Wire stripper
- [x] Precision side cutters
- [x] Precision craft knife
- [ ] Temperature-controlled soldering iron with fine tip
- [ ] Solder and flux
- [ ] Desoldering braid
- [ ] Tweezers
- [ ] Helping hands with magnifier
- [ ] Caliper
- [ ] Mini rotary drill
- [ ] Small drill bits
- [ ] Hot glue gun

Unchecked items require an inventory check before purchase.

## Software tools

- VS Code and PlatformIO (proposed)
- AVR-GCC and AVRDUDE
- Git and Codex

## Budget

| Category | Estimated cost |
| --- | ---: |
| Electronic components | EUR 20–35 |
| Prototyping | EUR 10–15 |
| Programmer | EUR 8–15 |
| Assembly materials | EUR 5–10 |
| Total excluding tools | EUR 43–75 |

Committed and actual costs: not yet recorded. Estimates exclude any additional tools and unverified delivery costs.

## Validation before purchase

- Verify minimum-voltage operation and CR2032 battery life.
- Check RTC breakout quiescent current and any indicator LEDs.
- Check programmer target voltage and prevent unintended battery charging.
- Measure available space and plan protection against condensation.
- Confirm manual control and passive component values.
