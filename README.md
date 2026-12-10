# Luciola

*The little light that follows the sun.*

Luciola is a DIY, battery-powered astronomical lighting controller for a plant terrarium.

<p align="center">
  <a href="https://www.vdvelde.com/fr/terrarium-bonsai/">
    <img src="https://www.vdvelde.com/wp-content/uploads/2026/10/70064-600x600.jpg" alt="Original Bonsai Terrarium with illuminated cork lid" width="360">
  </a>
  <br>
  <em>Original Bonsai Terrarium — product photo by vdvelde.com.</em>
</p>

## Starting point

The project starts with a commercially available [Bonsai Terrarium by vdvelde.com](https://www.vdvelde.com/fr/terrarium-bonsai/) (product 70064, 30 cm diameter, 32 cm height). Its cork lid contains five decorative LEDs powered by two AAA batteries and controlled by a manual switch.

The existing LED lighting is primarily decorative. Luciola automates the evening lighting so that you can enjoy the illuminated terrarium after sunset, while preserving its original appearance.

The LEDs are not a substitute for daylight. During the day, keep the terrarium in a well-lit location with indirect natural light, following the manufacturer's care recommendations.

For plant care and assembly instructions, see the supplier's [Care Tips](https://www.vdvelde.com/en/care-tips/).

Luciola is an independent DIY project, not affiliated with the terrarium supplier. The linked product image belongs to its respective rights holder.

## Intended behavior

- Switch on 30 minutes after local sunset.
- Switch off at 22:30 local time.
- Adjust automatically to seasonal changes and daylight saving time.
- Retain manual control.
- Operate offline, without Wi-Fi or cloud services.

## Design goals

- Compact, low-power electronics integrated into the cork lid.
- Reuse the existing LEDs and AAA batteries.
- Separate battery supply for the controller and real-time clock.
- Protect the electronics from condensation.
- Keep the design simple (KISS).

## Project status

Initial design. Hardware and firmware are not yet validated.

- [Functional specifications](docs/specifications.md)
- [Roadmap](docs/roadmap.md)
- [Bill of materials and tools](docs/bom.md)
- [Hardware component selection criteria](hardware/components.md)
