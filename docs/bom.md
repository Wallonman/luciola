# Bill of materials and tools

## Status

Preliminary list. Validate the electrical schematic, minimum supply voltage, power consumption and available space before ordering. Purchase links are examples, not endorsements. Direct product listings for the controller, RTC and MOSFET were identified on 2026-12-10. Remaining search links have not been individually verified. Availability, prices and compatibility must be checked before purchase. The RTC breakout supply voltage range must be validated separately from the RTC chip.  Table format inspired by the [JetBot BOM](https://jetbot.org/master/bill_of_materials.html).

## Electronic components

| Component | Quantity | Purpose | Notes | Purchase links |
| --- | ---: | --- | --- | --- |
| ATtiny85V-10PU | 3 | Low-power controller | Candidate | [Mouser](https://eu.mouser.com/en/ProductDetail/Microchip-Technology/ATTINY85V-10PU?qs=8jWQYweyg6PVwwefMyMCGw%3D%3D), [DigiKey](https://www.digikey.be/fr/products/detail/microchip-technology/ATTINY85V-10PU/735471) |
| RV-3028-C7 breakout | 1 | Real-time clock | Candidate | [Pimoroni](https://shop.pimoroni.com/products/rv3028-real-time-clock-rtc-breakout), [PiLover](https://www.pilover.com/en/shop/rv3028-real-time-clock-rtc-breakout/) |
| AO3400A and SOT-23 adapter | 3 | LED switching | Candidate; verify at minimum gate voltage | [DigiKey (MOSFET only)](https://www.digikey.de/en/products/detail/alpha-omega-semiconductor-inc/AO3400A/1855772); adapter TBD |
| CR2032 cell | 2 | Controller supply | To order after validation | [Mouser search](https://www.mouser.be/c/?q=CR2032) |
| CR2032 holder | 2 | Cell mounting | Candidate | [Mouser search](https://www.mouser.be/c/?q=CR2032%20holder) |
| AAA cells | 2 | LED supply | Existing supply; replacement if needed | [Mouser search](https://www.mouser.be/c/?q=AAA%20alkaline%20battery) |
| Five-LED board | 1 | Decorative lighting | Existing; reuse | [Original terrarium](https://www.vdvelde.com/fr/terrarium-bonsai/) |
| Miniature push button | 2 | Manual control | Candidate | [Mouser search](https://www.mouser.be/c/?q=miniature%20push%20button) |
| Resistors: 1 kΩ, 10 kΩ, 100 kΩ | 5 each | Bias and control | Values TBD | [Mouser search](https://www.mouser.be/c/?q=resistor%20assortment) |
| 100 nF capacitors | 5 | Decoupling | Candidate | [Mouser search](https://www.mouser.be/c/?q=100nF%20capacitor) |
| DIP-8 socket | 2 | Controller mounting | Candidate | [Mouser search](https://www.mouser.be/c/?q=DIP-8%20socket) |

Quantities include prototype spares. Exact unit prices are TBD.

## Prototyping and assembly

| Item | Quantity | Notes | Purchase links |
| --- | --- | --- | --- |
| Breadboard and jumper wires | 1 set | Generic item | [Amazon Belgium search](https://www.amazon.com.be/s?k=breadboard%20jumper%20wires) |
| Perforated prototype board | 1 | Generic item | [Amazon Belgium search](https://www.amazon.com.be/s?k=perforated%20prototype%20PCB) |
| Thin flexible wire | 1 set | Generic item | [Amazon Belgium search](https://www.amazon.com.be/s?k=28%20AWG%20flexible%20wire) |
| Miniature connectors | 1 set | Generic item | [Amazon Belgium search](https://www.amazon.com.be/s?k=miniature%20JST%20connectors) |
| Heat-shrink tubing | 1 set | Generic item | [Amazon Belgium search](https://www.amazon.com.be/s?k=heat%20shrink%20tubing) |
| AVR ISP programmer (USBasp candidate) and adapter | 1 | Verify macOS and 3 V target compatibility | [Amazon Belgium search](https://www.amazon.com.be/s?k=USBasp%20AVR%20ISP%20programmer%203.3V) |

## Tools

| Tool | Purchase links |
| --- | --- |
| Digital multimeter | [Amazon Belgium search](https://www.amazon.com.be/s?k=Digital%20multimeter) |
| Wire stripper | [Amazon Belgium search](https://www.amazon.com.be/s?k=Wire%20stripper) |
| Precision side cutters | [Amazon Belgium search](https://www.amazon.com.be/s?k=Precision%20side%20cutters) |
| Precision craft knife | [Amazon Belgium search](https://www.amazon.com.be/s?k=Precision%20craft%20knife) |
| Temperature-controlled soldering iron with fine tip | [Amazon Belgium search](https://www.amazon.com.be/s?k=Temperature-controlled%20soldering%20iron%20with%20fine%20tip) |
| Solder and flux | [Amazon Belgium search](https://www.amazon.com.be/s?k=Solder%20and%20flux) |
| Desoldering braid | [Amazon Belgium search](https://www.amazon.com.be/s?k=Desoldering%20braid) |
| Tweezers | [Amazon Belgium search](https://www.amazon.com.be/s?k=Tweezers) |
| Helping hands with magnifier | [Amazon Belgium search](https://www.amazon.com.be/s?k=Helping%20hands%20with%20magnifier) |
| Caliper | [Amazon Belgium search](https://www.amazon.com.be/s?k=Caliper) |
| Mini rotary drill | [Amazon Belgium search](https://www.amazon.com.be/s?k=Mini%20rotary%20drill) |
| Small drill bits | [Amazon Belgium search](https://www.amazon.com.be/s?k=Small%20drill%20bits) |
| Hot glue gun | [Amazon Belgium search](https://www.amazon.com.be/s?k=Hot%20glue%20gun) |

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

Estimates exclude any additional tools and unverified delivery costs.

## Validation before purchase

- Verify minimum-voltage operation and CR2032 battery life.
- Check RTC breakout quiescent current and any indicator LEDs.
- Check programmer target voltage and prevent unintended battery charging.
- Measure available space and plan protection against condensation.
- Confirm manual control and passive component values.
